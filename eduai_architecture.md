# EduAI Платформасының ЖИ-Архитектурасы және Өнім Техникалық Құжаттамасы

Бұл құжат **EduAI** — мектеп оқушыларына арналған сыныптан тыс іс-шараларды (үйірмелер, спорттық секциялар, дебат, еріктілік, технологиялық топтар) Жасанды Интеллект арқылы ұйымдастыратын заманауи мобилді веб-платформасының толық архитектуралық сәулетін қамтиды. 

Жоба тек **академиялық емес** сыныптан тыс белсенділіктерге арналған.

---

## 1. Деректер базасының құрылымы (Prisma Schema for PostgreSQL)

Өндірістік ортада оқушы белсенділігін және сыныптан тыс іс-шараларды тиімді басқару үшін келесі Prisma деректер моделі бекітілді. Бұл құрылым оқушының қай үйірмеге жазылғанын және оның рөлдік тексерістен өтуін толық бақылайды.

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

/// Сыныптан тыс іс-шаралар мен үйірмелер дерекқоры
model ExtracurricularActivity {
  id          String         @id @default(uuid())
  title       String         // Үйірменің/іс-шараның атауы (мысалы: "Пікірсайыс клубы")
  description String         // Толық сипаттамасы
  type        ActivityType   // Түрі: CLUB (Үйірме) немесе EVENT (Бір реттік іс-шара)
  direction   Direction      // Бағыты: SPORT, ART, VOLUNTEER, INTELLECTUAL, TECH
  schedule    String         // Өтетін уақыты мен кестесі (мысалы: "Сейсенбі, 16:00")
  location    String         // Өтетін орны (мысалы: "304-дәріс залы")
  memberCount Int            @default(0) // Тіркелген оқушылар саны
  createdAt   DateTime       @default(now())
  updatedAt   DateTime       @updatedAt
  registrations UserActivity[] // Оқушылардың тіркелімдер байланысы
}

/// Пайдаланушының сыныптан тыс белсенділіктерге қатысу деректері
model UserActivity {
  id         String             @id @default(uuid())
  userId     String             // Оқушының сыртқы ID-і (мысалы, Auth0 немесе Firebase)
  userName   String             // Оқушының аты-жөні
  userGmail  String             // Оқушының Gmail поштасы
  activityId String             // Тіркелген іс-шара ID-і
  activity   ExtracurricularActivity @relation(fields: [activityId], references: [id], onDelete: Cascade)
  status     RegistrationStatus @default(PENDING) // Тексерілу мәртебесі: PENDING, APPROVED, REJECTED
  hours      Int                @default(0) // Еріктілік немесе жұмыс сағаты (Мұғалім мақұлдағаннан кейін қосылады)
  feedback   String?            // Мұғалім-тексерушінің қалдырған пікірі немесе рецензиясы
  createdAt  DateTime           @default(now())
  updatedAt  DateTime           @updatedAt

  @@unique([userGmail, activityId]) // Бір оқушы бір үйірмеге тек бір рет өтінім бере алады
}

enum ActivityType {
  CLUB   // Тұрақты үйірмелер (мысалы: Шахмат, Робототехника)
  EVENT  // Бір реттік мектеп іс-шаралары (мысалы: Қайырымдылық концерт, Спартакиада)
}

enum Direction {
  SPORT        // Спорт және дене шынықтыру
  ART          // Музыка және өнер
  VOLUNTEER    // Еріктілер қозғалысы және экология
  INTELLECTUAL // Зияткерлік даму және дебат
  TECH         // Робототехника және технология
}

enum RegistrationStatus {
  PENDING  // Мұғалімнің тексеруін күтуде
  APPROVED // Тексеруші мақұлдады (үйірмеге сәтті қосылды / сағаттар есептелді)
  REJECTED // Өтінімнен бас тартылды
}
```

---

## 2. ЖИ Аналитикалық Скрипті (Next.js API Route - Route Handler)

Студент "Тесттер" бөлімінде 5 сұраққа жауап беріп, оны бекендке жолдаған кезде, ЖИ Студенттің қызығушылығын санаттар бойынша есептейді, тұлғалық бейімін талдап, деректер базасынан ең қолайлы сыныптан тыс іс-шараларды Prisma арқылы сүзіп шығарады.

Жол: `/app/api/ai/recommend/route.ts` (Next.js App Router, TypeScript)

```typescript
import { NextResponse } from 'next/server';
import { PrismaClient, Direction } from '@prisma/client';

const prisma = new PrismaClient();

interface OptionAnswer {
  category: 'Sports' | 'Arts' | 'Tech' | 'Social' | 'Volunteering';
  text: string;
}

interface RequestBody {
  name: string;
  gmail: string;
  answers: OptionAnswer[]; // Тест сұрақтарына таңдалған жауаптар
}

export async function POST(request: Request) {
  try {
    const body: RequestBody = await request.json();
    const { name, gmail, answers } = body;

    if (!name || !gmail || !answers || answers.length === 0) {
      return NextResponse.json({ error: 'Қажетті деректер толтырылмаған!' }, { status: 400 });
    }

    // 1. Санаттар жиілігін есептеу (ЖИ Аналитикалық бейімдеу негізі)
    const counts = { Sports: 0, Arts: 0, Tech: 0, Social: 0, Volunteering: 0 };
    answers.forEach(ans => {
      if (ans.category in counts) {
        counts[ans.category]++;
      }
    });

    // Ең басым бағытты анықтау
    let dominantCategory = 'Sports';
    let maxCount = 0;
    for (const [key, value] of Object.entries(counts)) {
      if (value > maxCount) {
        maxCount = value;
        dominantCategory = key;
      }
    }

    // 2. Дерекқор бағытына (Direction Enum) сәйкестендіру және ЖИ талдауын құру
    let dbDirection: Direction = Direction.SPORT;
    let aiEvaluation = '';
    let archetypeBadge = '';
    let badgeIcon = '';

    switch (dominantCategory) {
      case 'Sports':
        dbDirection = Direction.SPORT;
        aiEvaluation = `Сәлем, ${name}! ЖИ талдауы бойынша, сенің командалық рухың мен физикалық шыдамдылығың жоғары дамыған. Сен қысым астында жылдам шешім қабылдап, топты соңыңнан ерте аласың. Саған спорттық жарыстар, тактикалық үйірмелер және физикалық ептілікті қажет ететін іс-шаралар ең қолайлы болып табылады!`;
        archetypeBadge = 'Үздік Спорт Көшбасшысы (MVP)';
        badgeIcon = '🏀';
        break;
      case 'Arts':
        dbDirection = Direction.ART;
        aiEvaluation = `Құрметті ${name}! Сенің талдауың ерекше шығармашылық ойлау мен ландшафттық үйлесімділікті көрсетеді. Сахналық өнер, дизайн және мәдени жобалар сенің ішкі әлеміңді ашуға көмектеседі. Мектептегі концерттерді ұйымдастыру мен өнер үйірмелерінде сен ең басты жұлдыз бола аласың!`;
        archetypeBadge = 'Мәдениет және Өнер Майталманы';
        badgeIcon = '🎭';
        break;
      case 'Tech':
        dbDirection = Direction.TECH;
        aiEvaluation = `Аналитикалық зерттеу бойынша, ${name}, сенің логикалық ойлауың мен инженериялық дағдыларың басым. Сен күрделі алгоритмдерді шешіп, механикалық және бағдарламалық жүйелерді басқаруға бейімсің. Саған робототехника, AI зертханалары және шахмат стратегиялары өте жақсы сәйкес келеді!`;
        archetypeBadge = 'STEM Робототехника Пионері';
        badgeIcon = '🤖';
        break;
      case 'Social':
        dbDirection = Direction.INTELLECTUAL;
        aiEvaluation = `Тамаша шешімдер, ${name}! ЖИ сенің бойыңнан керемет шешендік өнер, rhetorical зияткерлік және дәлелді сөз сөйлеу қабілетін анықтады. Сен өз көзқарасыңды оңай қорғай аласың және көшбасшы ретінде дебаттарда, қоғамдық тыңдауларда мектептің бетке ұстар белсендісі боласың!`;
        archetypeBadge = 'Элиталық Шешен және Дебатшы';
        badgeIcon = '🗣️';
        break;
      case 'Volunteering':
        dbDirection = Direction.VOLUNTEER;
        aiEvaluation = `Құрметті ${name}, сенің бойыңда қоғамдық эмпатия және әлеуметтік жауапкершілік деңгейі өте жоғары. Сен табиғатты қорғауға, адамдарға көмектесуге және қайырымдылық істерге бейімсің. Еріктілік қозғалыстары арқылы сен әлемді жақсартуға үлкен үлес қоса аласың!`;
        archetypeBadge = 'Қоғам Батыры (Ерікті)';
        badgeIcon = '🤝';
        break;
    }

    // 3. Prisma арқылы деректер базасынан осы бағыттағы іс-шараларды сүзіп алу
    const recommendedActivities = await prisma.extracurricularActivity.findMany({
      where: {
        direction: dbDirection
      },
      take: 3,
      orderBy: {
        memberCount: 'desc'
      }
    });

    // 4. Жауапты қайтару
    return NextResponse.json({
      success: true,
      evaluation: aiEvaluation,
      archetype: archetypeBadge,
      icon: badgeIcon,
      recommendations: recommendedActivities
    });

  } catch (error) {
    console.error('AI Recommendation Error:', error);
    return NextResponse.json({ error: 'Серверлік қате орын алды' }, { status: 500 });
  }
}
```

---

## 3. Фронтенд интерфейсі (React + Tailwind CSS)

Төмендегі React компоненті шыныморфизм (Glassmorphism) стилінде жасалған. Ол ЖИ-дің талдау нәтижесін және оқушыға ұсынылған үйірмелердің карточкаларын интерактивті батырмаларымен бірге көрсетеді.

Жол: `/components/TestResult.tsx` (React JSX, Tailwind)

```tsx
import React, { useState } from 'react';

interface Activity {
  id: string;
  title: string;
  description: string;
  type: 'CLUB' | 'EVENT';
  schedule: string;
  location: string;
  icon?: string;
}

interface TestResultProps {
  evaluation: string;
  archetype: string;
  icon: string;
  recommendations: Activity[];
  onBackToQuiz: () => void;
}

export const TestResult: React.FC<TestResultProps> = ({
  evaluation,
  archetype,
  icon,
  recommendations,
  onBackToQuiz
}) => {
  const [joinedIds, setJoinedIds] = useState<string[]>([]);
  const [loadingId, setLoadingId] = useState<string | null>(null);

  // Үйірмеге жазылу/шығу әрекеті
  const handleToggleJoin = async (activityId: string, title: string) => {
    setLoadingId(activityId);
    
    // Жазылудың модельдік кідірісі (Realistic network delay)
    await new Promise(resolve => setTimeout(resolve, 800));
    
    if (joinedIds.includes(activityId)) {
      setJoinedIds(joinedIds.filter(id => id !== activityId));
    } else {
      setJoinedIds([...joinedIds, activityId]);
    }
    setLoadingId(null);
  };

  return (
    <div className="w-full max-w-3xl mx-auto my-8 p-6 md:p-8 rounded-3xl border border-white/10 bg-slate-950/40 backdrop-blur-xl shadow-2xl transition-all">
      {/* Керемет 3D стиліндегі Бас Белгі */}
      <div className="flex flex-col items-center text-center mb-8">
        <div className="w-20 h-20 mb-4 rounded-2xl bg-gradient-to-br from-indigo-500 via-purple-500 to-pink-500 flex items-center justify-center text-4xl shadow-lg shadow-purple-500/20 border border-white/20 animate-pulse">
          {icon}
        </div>
        <span className="px-3 py-1 text-xs font-semibold uppercase tracking-wider text-cyan-400 bg-cyan-400/10 border border-cyan-400/20 rounded-full mb-2">
          ЖИ Талдау Нәтижесі
        </span>
        <h2 className="text-2xl md:text-3xl font-extrabold text-white tracking-tight">
          {archetype}
        </h2>
      </div>

      {/* ЖИ-дің Тұлғалық Бағалау Жолдары */}
      <div className="p-5 rounded-2xl border border-white/5 bg-white/5 backdrop-blur-md mb-8">
        <p className="text-slate-300 leading-relaxed text-sm md:text-base">
          {evaluation}
        </p>
      </div>

      {/* Ұсынылатын үйірмелердің басы */}
      <div className="mb-6 flex justify-between items-center">
        <h3 className="text-lg font-bold text-white flex items-center gap-2">
          ✨ ЖИ ұсынатын сыныптан тыс іс-шаралар:
        </h3>
        <span className="text-xs text-slate-400">Сіздің бейіміңіз бойынша іріктелді</span>
      </div>

      {/* Үйірмелердің Карточкаларының Торы */}
      <div className="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8">
        {recommendations.map(act => {
          const isEnrolled = joinedIds.includes(act.id);
          const isLoading = loadingId === act.id;

          return (
            <div 
              key={act.id} 
              className="flex flex-col h-full p-6 rounded-2xl border border-white/10 bg-slate-900/30 hover:bg-slate-900/50 hover:border-white/20 hover:-translate-y-1 transition-all duration-300 relative group"
            >
              {/* Карточка басы */}
              <div className="flex justify-between items-start mb-4">
                <span className="text-xs font-bold px-2.5 py-0.5 rounded-md bg-purple-500/10 border border-purple-500/20 text-purple-300">
                  {act.type === 'CLUB' ? 'ҮЙІРМЕ' : 'ІС-ШАРА'}
                </span>
                <span className="text-2xl">{act.icon || '🎯'}</span>
              </div>

              {/* Карточка мазмұны */}
              <h4 className="text-base font-bold text-white mb-2 tracking-tight group-hover:text-cyan-400 transition-colors">
                {act.title}
              </h4>
              <p className="text-xs text-slate-400 line-clamp-3 mb-4 leading-relaxed">
                {act.description}
              </p>

              {/* Кестесі мен Орны */}
              <div className="mt-auto pt-4 border-t border-white/5 text-xs text-slate-400 space-y-1.5 mb-5">
                <div className="flex items-center gap-2">
                  <span>📅</span> <span>{act.schedule}</span>
                </div>
                <div className="flex items-center gap-2">
                  <span>📍</span> <span className="text-cyan-400">{act.location}</span>
                </div>
              </div>

              {/* Интерактивті батырма */}
              <button
                disabled={isLoading}
                onClick={() => handleToggleJoin(act.id, act.title)}
                className={`w-full py-2.5 px-4 rounded-xl text-xs font-bold tracking-wider uppercase transition-all duration-300 flex items-center justify-center gap-2 cursor-pointer ${
                  isEnrolled 
                    ? 'bg-emerald-500/10 hover:bg-emerald-500/25 border border-emerald-500/30 text-emerald-400' 
                    : 'bg-gradient-to-r from-indigo-600 to-purple-600 hover:from-indigo-500 hover:to-purple-500 border border-white/10 text-white shadow-md hover:shadow-indigo-500/20'
                }`}
              >
                {isLoading ? (
                  <span className="flex items-center gap-1.5">
                    <span className="w-3 h-3 border-2 border-white/30 border-t-white rounded-full animate-spin"></span>
                    Жүктелуде...
                  </span>
                ) : isEnrolled ? (
                  <span>✓ Жазылдыңыз (Шығу)</span>
                ) : (
                  <span>{act.type === 'CLUB' ? 'Үйірмеге жазылу' : 'Іс-шараға қатысу'}</span>
                )}
              </button>
            </div>
          );
        })}
      </div>

      {/* Қайта өту батырмасы */}
      <div className="flex justify-center border-t border-white/5 pt-6">
        <button
          onClick={onBackToQuiz}
          className="text-xs text-slate-400 hover:text-white transition-colors cursor-pointer flex items-center gap-1.5"
        >
          ← Тестті қайта тапсыру
        </button>
      </div>
    </div>
  );
};
```

---

## 4. Басты беттегі Адаптивті Сәлемдесу және Персонализация (Product Management Framework)

Басты беттегі (Dashboard) қарсы алу және іс-шараларды сұрыптау блогы — бұл мектептегі сыныптан тыс жұмыстардың маңызды қозғалтқышы. Академиялық пәндер мүлде болмағандықтан, ЖИ оқушының **сыныптан тыс белсенділік деңгейіне** қарай сәлемдесу мәтіндері мен ұсыныстарын 3 түрлі деңгейге бейімдейді:

### Адаптивті сәлемдесудің 3 деңгейлі құбылуы:

```mermaid
graph TD
    User([Оқушы]) --> DB{Дерекқорды тексеру}
    DB -->|Үйірмелер = 0, Сағат = 0| L1[Бастаушы деңгей]
    DB -->|Үйірмелер > 0, Сағат < 20| L2[Белсенді оқушы деңгейі]
    DB -->|Үйірмелер >= 3, Сағат >= 20| L3[Көшбасшы деңгейі]

    L1 -->|ЖИ Жолдауы| M1["Сәлем, Қарақат! Сыныптан тыс іс-шараларды әлі зерттемедіңіз бе? Оларды қазір ашыңыз!"]
    L2 -->|ЖИ Жолдауы| M2["Сәлем, Қарақат! Бүгін сенің белсенді үйірмелеріңде жаңа іс-шаралар күтуде. Кестеңді тексер!"]
    L3 -->|ЖИ Жолдауы| M3["Сәлем, Қарақат! Сен мектеп өмірінде нағыз батырсың! Көшбасшылық өтінімдерің расталды."]
```

1. **Бастаушы немесе Артта қалып қойған деңгей (Beginner / Awaiting)**:
   - **Кімге арналған**: Әлі ешқандай үйірмеге жазылмаған немесе белсенділігі төмен оқушылар.
   - **ЖИ Сәлемдесу мәтіні**: `"Сәлем, Қарақат! Сыныптан тыс іс-шараларды әлі зерттемедіңіз бе? Бүгін мектебіңізде сізді қызықтыратын жаңа үйірмелер ашылды!"`
   - **ЖИ Ұсыныстары**: Ең жеңіл, оңай қосылуға болатын және достары көп тіркелген үйірмелерді ("Гроссмейстерлік шахмат", "Волейбол үйірмесі") каталогтың алдына шығарып, "Қызығушылықтар тестінен" өтуді бірінші орынға қояды.

2. **Орташа немесе Белсенді деңгей (Active)**:
   - **Кімге арналған**: 1 немесе 2 үйірмеге жазылған, белсенділігі жақсы оқушылар.
   - **ЖИ Сәлемдесу мәтіні**: `"Сәлем, Қарақат! Жақсы қарқын алып келесіз. Бүгін сіз қатысатын үйірмелерде жаңа дайындықтар мен оқиғалар күтуде. Апталық кестеңізді тексеріңіз!"`
   - **ЖИ Ұсыныстары**: Оқушының белсенді бағытына сай (мысалы, спорт болса, футбол құрамасына өтінім беруді ұсыну) іс-шараларды іріктейді және еріктілік сағаттарын растау деңгейін көрсетеді.

3. **Озық немесе Көшбасшы деңгей (Advanced Leader)**:
   - **Кімге арналған**: 3-тен астам үйірмеге жазылған, 20-дан астам еріктілік сағаты бар, мектеп белсенділері.
   - **ЖИ Сәлемдесу мәтіні**: `"Сәлем, Қарақат! Сіз мектеп өмірінде нағыз батырсың! Белсенділік көрсеткіштеріңіз өте жоғары. Көшбасшылық жобалар мен жаңа өтінімдеріңізді көріңіз."`
   - **ЖИ Ұсыныстары**: Күрделі мектепаралық іс-шараларды ("Е-Sports мектепаралық кубогы", "Қайырымдылық гала-кешін ұйымдастыру") бірінші орынға шығарып, оқушыға жаңа үйірме ашу немесе мектеп жобасын тікелей басқару көшбасшылықтарын ұсынады.

---

## 5. Мұғалімдерге арналған ЖИ Авто-тексеру және Авто-бағалау (Backend Architecture)

Платформаның Мұғалім-Тексеруші бөлімінде ЖИ оқушылардың сыныптан тыс істері бойынша тапсырған **есептемелерін, рефлексиялық эсселерін немесе еріктілік есептерін** талдап, мұғалімге шешім қабылдауға көмектесетін дайын пікір мен ұсынылатын бағаны (A, B, C) береді.

### ЖИ Авто-тексерудің жұмыс істеу механизмі:

1. **Деректерді қабылдау**: Оқушы өз портфолиосында еріктілік немесе үйірме белсенділігін аяқтағаннан кейін (мысалы: "Саябақ тазалауға қатыстым, 10 ағаш ектім, командамен суару жүйесін реттедік") мәтіндік есеп (Reflection Essay) тапсырады.
2. **NLP Семантикалық талдау**: 
   - **Мағыналық тексеріс**: Мәтіннің үйірме тақырыбына сәйкестігін NLP (Natural Language Processing) арқылы бағалайды.
   - **Кілт сөздерді іздеу**: Оқиғаның мазмұнындағы кілт сөздерді тексереді (мысалы: "экология", "саябақ", "ағаш отырғызу", "команда").
   - **Көлем мен Сауаттылық**: Жазылған мәтіннің көлемін (минимум 50 сөз) және сөйлем құрылымының сауаттылығын бағалайды.
3. **Дайын Рецензия мен Ұсынылатын баға**:
   - Егер есеп толық әрі мазмұнды болса: `Баға: А`, `Рецензия: "ЖИ Тексеруі: Оқушы саябақ тазалау бойынша еріктілік жұмысын өте жақсы, мазмұнды сипаттаған. 10 еріктілік сағатын толық мақұлдауды ұсынамын."`
   - Егер мәтін тым қысқа немесе сәйкес емес болса: `Баға: С`, `Рецензия: "ЖИ Тексеруі: Оқушының есептемесі өте қысқа және іс-шара мазмұнына сәйкес келмейді. Өтінімді қабылдамауды немесе қайта жазуға жіберуді ұсынамын."`

Мұғалім-Тексеруші бұл дайын баға мен пікірді көріп, өз уақытын үнемдей отырып, **"Мақұлдау"** немесе **"Бас тарту"** батырмасын бір рет басу арқылы мектеп әкімшілік шешімін бекітеді.
