# מסירה: StarList

דף קצר למי שממשיך את הפרויקט. נכתב ב-13.12.2026 מתוך הקוד והתיעוד במאגר.

## איפה זה עומד

- **מה זה:** אפליקציה למשימות והרגלים עם מטבעות שבונים בהם "גלקסיה", וצ'אט AI שעוזר להגדיר משימות.
- **היוצרים:** עופרי ויעל מושקוביץ.
- **הטכנולוגיה:**
  - צד שרת: Java 25 ו-Spring Boot 4, פרויקט Maven מרובה מודולים (`app`, `controller`, `service`, `repository`, `model`) בתיקיית `StarList-Backend`.
  - צד לקוח: React 18, TypeScript, Vite ו-Tailwind בתיקיית `frontend`.
  - בסיס נתונים: PostgreSQL. ה-AI דרך OpenAI.
  - פריסה ב-AWS: Amplify, Cognito, Elastic Beanstalk, RDS ו-S3. התיאור ב-`aws/architecture-diagram.md` וב-`aws/service-rationale.md`.
- **הענפים:** `main` עודכן לאחרונה ב-31.8 (PR #77). הענף העדכני ביותר הוא `feature/showcase` מ-19.10. הוא כולל את `fix/dev_issues`, תיקונים להרגלים בכמה ימים בשבוע, README מעודכן וקבצים להצגת הפרויקט, והוא עוד לא מוזג ל-`main`.

## מה פתוח

1. **למזג את `feature/showcase` ל-`main`** (או לפתוח עליו PR). הענף מוסיף `ddl-auto: update` לפרופיל prod. כדאי לוודא שזה מכוון, כי ב-prod זה משנה את הסכמה של בסיס הנתונים אוטומטית.
2. **מה שנשאר במפת הדרכים ב-README:** התאמה לנייד, עוד אפשרויות לעיצוב הגלקסיה ופיצ'רים חברתיים.
3. **PRs ו-issues פתוחים ב-GitHub:** לא נבדקו בזמן כתיבת הדף.

## איך מריצים

- **בסיס נתונים מקומי:** `docker compose up` מתיקיית השורש (PostgreSQL 17 על פורט 5431). ב-dev כתובת בסיס הנתונים מגיעה ממשתנה הסביבה `DOCKER_DB_URL`.
- **צד שרת:** מתיקיית `StarList-Backend`, להריץ `./mvnw spring-boot:run -pl app`. הבדיקות: `./mvnw test`.
  - יש שלושה פרופילים: dev, test (H2 בזיכרון) ו-prod.
  - ב-prod ההגדרות מגיעות ממשתני סביבה: `AWS_DB_URL`, `AWS_DB_USERNAME`, `AWS_DB_PASSWORD`, `OPENAI_API_KEY`, `S3_IMAGES_BASE_URL` ו-`JWT_ISSUER_URI`.
  - בדיקת תקינות: `GET /check/health`.
- **צד לקוח:** מתיקיית `frontend`, להריץ `npm install` ואחר כך `npm run dev`.
- **הקמת AWS:** `aws/setup.sh`.

## את מי לשאול

- עופרי ויעל מושקוביץ.
