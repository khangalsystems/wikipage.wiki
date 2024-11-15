# Код бичих шилдэг туршлага

## 1. Тодорхойлох нэрсийг ашигла

Хувьсагчдын нэрс, функцүүдийн нэрс аль болох дүрсэлсэн байх ёстой. Жишээлбэл, та дүр, овог нэрийн талаар зарим лавлагаа хийхийг хүсч байна гэж бодъё. Энэ тохиолдолд та "нэр"-ийн оронд "нэр Эмч" болон "овог Эмч" гэж дууддаг хувьсагчийг ашиглаж болно. Хэрэв та "n"-г ашиглавал бүр ч муу. Яагаад? Учир нь энэ синтаксийг ашигласнаар хувьсагч ямар утгатай болохыг хэн ч ойлгох боломжтой.

Мөн функцийн талаар юу хэлэх вэ? За, функцын нэр үйл үгээр эхлэх ёстой. Жишээлбэл, хэрэв надад эмчийн нэрийг буцаах функц байгаа бол би зөвхөн "нэр" гэж дууддаг функцийг ашиглахын оронд "getPhysicianName" гэж дууддаг функц үүсгэж болно.

**Жишээ:**

```javascript
// Буруу:
let n = "John";
let a = 25;

// Зөв:
let physicianName = "John";
let physicianAge = 25;

// Функц:
function calculate(a, b) {
    return a + b;
}

function calculateTotalCost(itemPrice, taxRate) {
    return itemPrice + taxRate;
}

```
![image](https://github.com/user-attachments/assets/95e2583b-4e25-47b2-a4a2-e8738a757bf2)


---

## 2. Унших боломжтой код үүсгэхийн тулд хоосон мөрүүдийг ашиглана

Хоосон мөрүүдээр бид кодоо ойлгомжтой болгох боломжтой. Нэмэлт шугам нь функцууд хаана дуусч байгааг хялбар аргаар тодорхойлоход ашигтай байх болно. Мөн бид хувьсагчийн мэдэгдлийг функцийн үйл ажиллагаанаас салгахын тулд хоосон мөрүүдийг ашиглаж болно. Эцэст нь, хэрэв та хүсвэл буцаасан утгын өмнө нэмэлт мөр нэмж болно.

```
// Буруу:
function addNumbers(a, b) {
    let result = a + b;
    console.log(result);
    return result;
}

// Зөв:
function addNumbers(a, b) {
    let result = a + b;

    console.log(result);

    return result;
}
```

![image](https://github.com/user-attachments/assets/9ee24171-c24f-4e75-9148-7d121de3e082)


---

## 3. Функц руу гурваас илүү параметр илгээж болохгүй

Бид унших боломжтой функц хийх ёстой гэдгийг санаарай. Гурван параметртэй байж, тэдгээрийн логикийг функц дотор дагах нь олон параметртэй байж, параметрүүдийг хаана ашиглаж байгааг хайж олохоос илүү хялбар байдаг.

Хэрэв бид гурваас дээш параметр ашиглах шаардлагатай бол функц руу нэг объектыг илгээж, шаардлагатай бол объектын түлхүүрүүдийг ашиглаж болно. Хэрэв та функц руу олон параметр илгээх шаардлагатай бол дараах зүйлийг шалгана уу.

```
// Буруу:
function createUser(name, age, gender, email, phone) {
    return { name, age, gender, email, phone };
}

// Зөв:
function createUser(userDetails) {
    const { name, age, gender, email, phone } = userDetails;
    return { name, age, gender, email, phone };
}

let user = createUser({
    name: "John",
    age: 25,
    gender: "Male",
    email: "john@example.com",
    phone: "123456789"
});
```

![image](https://github.com/user-attachments/assets/67e74290-84c1-4789-8171-0cd796eac223)

---

## 4. Функцууд зөвхөн нэг л зүйлийг хийх ёстой гэдгийг санаарай

Заримдаа бид яарч, эсвэл нэг функцээр асуудлаа шийдэхийг хүсч, олон зүйл хийдэг функц бичдэг гэдгийг би мэднэ. Үүнийг хийхээс зайлсхий. Функц нь нэг зүйлийг хийх ёстой. Нэг цогц функцтэй байснаас хоёр ба түүнээс дээш богино, хялбар функцтэй байх нь дээр.

```
// Буруу:
function processUser(user) {
    user.isActive = true;
    sendEmail(user.email);
}

// Зөв:
function activateUser(user) {
    user.isActive = true;
}

function notifyUser(email) {
    sendEmail(email);
}
```

![image](https://github.com/user-attachments/assets/78e0a0a7-2258-4e8d-b3d6-ad1ea2d8e53a)



---

## 5. Функц нь жижиг байх ёстой

Хэрэв та олон мөр бүхий функц хийх шаардлагатай бол функцийн оронд класс ашиглах нь илүү зөв байж магадгүй гэдгийг анхаарч үзэх хэрэгтэй. Таны функц зөвхөн нэг л зүйлийг хийх ёстой гэдгийг санаарай.

```
// Буруу:
function generateReport(users) {
    users.forEach(user => {
        console.log(user.name + " - " + user.email);
    });
    console.log("Report Complete");
}

// Зөв:
function logUserDetails(user) {
    console.log(user.name + " - " + user.email);
}

function generateReport(users) {
    users.forEach(logUserDetails);
    console.log("Report Complete");
}
```



---

## 6. Мөр дэх тэмдэгтүүдийн тоог багасгах

Бид уншихад хялбар код үүсгэхийг хүсч байгаагаа санаарай. Кодын урт мөр байхаас зайлсхий. Шугамын хэмжээ нь таны дэлгэцэнд багтах ёстой бөгөөд ингэснээр та хэвтээ гүйлгэх шаардлагагүй болно. Кодын форматыг хянах боломжийг олгодог хөөрхөн гэх мэт олон хэрэгсэл байдгийг санаарай.

```
// Буруу:
let longString = "This is a very long string that should ideally be broken into multiple lines to improve readability.";

// Зөв:
let longString = "This is a very long string " +
                 "that should ideally be broken " +
                 "into multiple lines to improve readability.";
```

---

## 7. Сэтгэгдэл ашиглахаас зайлсхий

Заримдаа кодыг хадгалахад хэцүү байдаг. Бид ч гэсэн сэтгэгдлүүдийг хадгалах ёстой гэж төсөөлөөд үз дээ! Бид хэрхэн сэтгэгдэл бичихээс зайлсхийх вэ? Бид тайлбарлах нэр ашиглаж болно. Хэрэв бидний код ойлгомжтой бол бидэнд тайлбар хэрэггүй. Хэрэв бид сэтгэгдэл үүсгээд хэн нэгэн кодыг өөрчлөх шаардлагатай бол энэ хүн сэтгэгдлийг шинэчилсэн гэдгийг батлах боломжгүй. Хэрэв та сэтгэгдэл ашиглаж байгаа бол манай код хангалттай тодорхой бус байгаатай холбоотой гэдгийг санаарай. Гэхдээ та заримдаа сэтгэгдэл нэмэх шаардлагатай гэж бодож магадгүй, хэрэв тийм бол, зөвхөн зарим онцгой тохиолдолд тайлбарыг ашиглана уу.

```
// Буруу:
// This function calculates the total cost
function calc(a, b) {
    return a + b;
}

// Зөв:
function calculateTotalCost(price, tax) {
    return price + tax;
}
```

---

## 8. Push үүсгэхдээ тайлбарласан зурвас үүсгэ

Бид Илгээхдээ тайлбарласан мессеж бичих ёстой. Хэрэв бид хэдэн сарын дараа код маань юу хийж байгааг санахыг хүсвэл энэ зурвас хэрэг болно. Бидэнд тийм ч их мэдээлэл өгөхгүй мессежээс зайлсхий. Хэрэв та зөвхөн "refactoring" гэх мэт мессеж бичдэг бол энэ нь дараах хөгжүүлэгчдийн хувьд хангалттай тодорхой биш байж магадгүй юм.

```
# Буруу:
git commit -m "fix"

# Зөв:
git commit -m "Fix calculation bug in total cost function"
```

![image](https://github.com/user-attachments/assets/28f5f557-646d-4da2-8009-103306849ecb)


---

## 9. Unit Test Нэгжийн тестийг ашиглаж, Туршилтад тулгуурласан хөгжүүлэлтийг дадлага хий

Заримдаа бид нэгжийн шалгалтыг цаг үрсэн гэж боддогийг би мэднэ. Гэхдээ надад итгээрэй, энэ бол худлаа. Үнэн хэрэгтээ нэгжийн туршилтууд ажилладаг. Хэн нэгэн таны хэдэн сарын өмнө үүсгэсэн кодтой ажиллаж байна гэж төсөөлөөд үз дээ, шинэ хөгжүүлэгч ямар нэг зүйлийг шийдэж байгаа кодыг үүсгэсэн боловч энэ нь бусад функцийг эвдэж байна. Та эсвэл бусад хөгжүүлэгч код эвдэрч байгааг яаж мэдэх вэ? Хэрэв төсөл нь нэгжийн туршилттай бол эдгээр асуудлыг тодорхойлоход хялбар байх болно. Тийм ээ, заримдаа бид маш богино хугацаанд олон зүйлийг хүргэх шаардлагатай болдог гэдгийг би мэднэ, гэхдээ таны нэгжийн туршилтанд хөрөнгө оруулалт хийх нэмэлт цаг нь ирээдүйд маш их цаг хэмнэх болно.

Сайн туршлагын хувьд эхлээд нэгжийн тестээ үүсгэ; Энэ нь бүтэлгүйтэх нь тодорхой бөгөөд таны горимыг үргэлжлүүлэн үүсгэх эсвэл кодыг шинэчлэх, эцэст нь нэгжийн тестээ дахин ажиллуулах; энэ амжилттай ажиллах болно. Ингэж ажиллахын давуу тал нь өөрт тулгараад байгаа асуудлаа шийдэхэд илүү сайн хандах боломжтой юм.

```
// Тест бичих:
function add(a, b) {
    return a + b;
}

test('adds 1 + 2 to equal 3', () => {
    expect(add(1, 2)).toBe(3);
});
```

---

## 10. Дизайн загварт суралц

"Дизайн загвар" бол маш өргөн сэдэв юм. Танилцуулга болгон хэлэхэд, хэрэв та Дизайны хэв маягийг судалж байгаа бол зарим мастер хөгжүүлэгчид програм хангамжид нийтлэг асуудалтай тулгарсан үед олж мэдсэн шийдлүүдийг мэдэж болно. Мөн энэ нь дугуйг дахин зохион бүтээхээс зайлсхийх боломжийг бидэнд олгодог.

```
function createUser(name, age) {
    return { name, age, isActive: true };
}

let user = createUser("John", 25);
```

---

## 11. Visual Studio дээр GitHub AI суулгана

![image](https://github.com/user-attachments/assets/554bbfca-6ddb-4f2f-a60f-855435861cd3)


---

## 12. Программын үйл ажиллагааны процессийн диаграм үүсгэж тэрний дагуу программчлах

![image](https://github.com/user-attachments/assets/ca1aa5dc-6be9-41de-8196-a3743196452b)


---

## 13. Тухайн нэг бодолтын алгоритм үүсгэж тэрний дагуу программчлах

![image](https://github.com/user-attachments/assets/35e5cd45-3dec-4983-82c5-04f55700438a)


---

## 14. Энгийн Function wait function ямар үед бичих тайлбар ялгаа

```
// Wait function
function wait(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}

async function example() {
    console.log("Start");
    await wait(2000);
    console.log("End");
}
example();

```

---

## 15. Текст, тоо, мөнгөний формат

```
let number = 1234567.89;

// АНУ-ын формат
console.log(number.toLocaleString('en-US')); // "1,234,567.89"

// Германы формат
console.log(number.toLocaleString('de-DE')); // "1.234.567,89"

// Мөнгөн тэмдэгттэй
console.log(number.toLocaleString('en-US', { style: 'currency', currency: 'USD' })); // "$1,234,567.89
::contentReference[oaicite:0]{index=0}
 ```

```markdown
## 16. ESLint ашиглан кодыг стандартчлах

### ESLint гэж юу вэ?

ESLint нь JavaScript кодуудыг шинжилж, стандарт болон сайн туршлагыг хангах зорилготой хэрэгсэл юм. Энэ нь алдааг эрт илрүүлж, кодын чанарыг сайжруулдаг.

---

### ESLint суулгах

1. ESLint-ийг суулгах:
   ```bash
   npm install eslint --save-dev
   ```

2. Тохиргооны файл үүсгэх:
   ```bash
   npx eslint --init
   ```

   **Тохиргооны асуултуудын сонголт:**
   - Ямар төрлийн төсөл дээр ажиллаж байна (JavaScript, TypeScript гэх мэт).
   - Модулийн системийн сонголт (CommonJS эсвэл ES Modules).
   - Хаана ажиллуулах вэ (Browser, Node.js).
   - Кодын стилийг сонгох (Airbnb, Standard, Google).
   - Форматлах хэрэгсэлтэй ашиглах эсэх (Prettier).

3. Тохиргооны файл `eslintrc.json` эсвэл `eslintrc.js` үүснэ.

   **Жишээ тохиргоо:**
   ```json
   {
       "env": {
           "browser": true,
           "es2021": true
       },
       "extends": "eslint:recommended",
       "parserOptions": {
           "ecmaVersion": 12,
           "sourceType": "module"
       },
       "rules": {
           "semi": ["error", "always"],
           "quotes": ["error", "double"]
       }
   }
   ```

---

### ESLint ажиллуулах

**Кодыг шалгах:**
```bash
npx eslint your-file.js
```

**Алдааг автоматаар засах:**
```bash
npx eslint your-file.js --fix
```

---

### Prettier-тэй хамт ашиглах

1. Prettier суулгах:
   ```bash
   npm install prettier eslint-config-prettier eslint-plugin-prettier --save-dev
   ```

2. ESLint тохиргоонд Prettier нэмэх:
   ```json
   {
       "extends": [
           "eslint:recommended",
           "plugin:prettier/recommended"
       ]
   }
   ```

3. Prettier-тэй форматын зөрчлийг засах:
   ```bash
   npx eslint your-file.js --fix
   ```

---

### Зөвлөгөө

- Текст редактортоо ESLint залгаас суулгаарай (Visual Studio Code, WebStorm гэх мэт).
- CI/CD процесст ESLint-ийг нэвтрүүлж, кодын чанарыг автоматаар баталгаажуулна.

**Жишээ код:**

```javascript
// Буруу:
let x = "Test";

// Зөв:
const x = "Test";
```
```