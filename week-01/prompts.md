# Week 01 – Prompt Engineering

## Exercise 4: Algorithm Efficiency – Two Sum

### 1. الأمر الضعيف

```text
سرّع هذا الكود البرمجي، وحسّن أداءه مع الحفاظ على صحة النتائج:
```

```python
def two_sum(nums, target):
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                return [i, j]
    return None

print(two_sum([2, 7, 11, 15], 9))
```

### 2. الأمر المحسّن باستخدام T-C-R-E-I

**T – Task (المهمة والدور)**

أنت مهندس برمجيات متخصص في لغة Python وتصميم الخوارزميات وتحليل كفاءتها. حلّل الكود المرفق الذي ينفذ خوارزمية Two Sum، وأعد كتابة الحل بهدف تحسين التعقيد الزمني من \(O(N^2)\) إلى \(O(N)\).

**C – Context (السياق والقيود)**

حلّل الكود المرفق الذي ينفذ خوارزمية Two Sum، وأعد كتابة الحل بهدف تحسين التعقيد الزمني من  O(N²) إلى O(N) ، يجب استخدام بنية البيانات Dictionary (Hash Map)
 حيث يجب البحث في كل دورة عن الرقم المكمل باستخدام complement = target - num 

**R – References (المراجع)**

اعتمد على الكود الأصلي، وحافظ على سلوكه من حيث إرجاع الفهارس وليس القيم.

**E – Evaluate (التقييم)**

اختبر الحالات التالية: قائمة فارغة، عدم وجود حل، أرقام سالبة، تكرار نفس الرقم، وحالة عادية. استخدم `assert`، واشرح التعقيد الزمني والمكاني.

**I – Iterate (التكرار والتحسين)**

راجع الحل وتأكد من نجاح جميع الاختبارات وتحقيق التعقيد الزمني \(O(N)\). إذا وجدت مشكلة، أصلحها ثم أعد الاختبارات.

**صيغة الإخراج:** الكود المحسّن كاملاً، جدول مقارنة، اختبارات `assert` والنتائج المتوقعة.

### 3. الحل المحسّن باستخدام Dictionary

```python
def two_sum(nums, target):
    seen = {}

    for i, num in enumerate(nums):
        complement = target - num

        if complement in seen:
            return [seen[complement], i]

        seen[num] = i

    return None
```

### 4. اختبارات Assert

```python
# Test 1: Empty List
assert two_sum([], 9) is None

# Test 2: No Solution
assert two_sum([1, 2, 3], 10) is None

# Test 3: Negative Numbers
assert two_sum([-3, 4, -1, 6], 3) == [0, 3]

# Test 4: Duplicate Numbers
assert two_sum([3, 3], 6) == [0, 1]

# Test 5: Normal Case
assert two_sum([2, 7, 11, 15], 9) == [0, 1]

print("All tests passed successfully!")
```

النتيجة المتوقعة:

```text
All tests passed successfully!
```

### 5. جدول المقارنة

| وجه المقارنة | الحل القديم | الحل الجديد |
|---|---|---|
| بنية البيانات | قائمة (List) | قاموس (Dictionary) |
| عدد الحلقات | حلقتان متداخلتان | حلقة واحدة |
| طريقة البحث | مقارنة كل عنصر بالعناصر التالية | البحث عن الرقم المكمل (Complement) |
| التعقيد الزمني | \(O(N^2)\) | \(O(N)\) في المتوسط |
| التعقيد المكاني | \(O(1)\) | \(O(N)\) |

### 6. التقييم والتحسين (Evaluate → Iterate)

- البحث في القاموس يستغرق زمناً متوسطاً \(O(1)\) لكل دورة.
- المرور مرة واحدة يجعل التعقيد الزمني الكلي \(O(N)\) في المتوسط.
- قد يحتاج القاموس إلى مساحة إضافية \(O(N)\).
- يجب البحث عن المكمل قبل تخزين الرقم الحالي حتى لا يُستخدم العنصر نفسه مرتين.


---

## Exercise 1: تحسين وهيكلة كود OOP

### 1. الأمر الضعيف

```text
حوّل هذا الكود إلى البرمجة كائنية التوجه (OOP):
```

```python
emp_names = ["Ahmad", "Sarah", "Omar"]
emp_types = ["FullTime", "PartTime", "FullTime"]
emp_hours = [160, 80, 150]

def calc_salaries():
    for i in range(len(emp_names)):
        if emp_types[i] == "FullTime":
            print(emp_names[i], emp_hours[i] * 25 + 500)
        else:
            print(emp_names[i], emp_hours[i] * 20)

calc_salaries()
```

### 2. الأمر المحسّن باستخدام T-C-R-E-I

**T – Task (المهمة والدور)**

أنت مهندس برمجيات خبير في لغة Python وتصميم البرمجيات كائنية التوجه (Object-Oriented Programming)، ومتخصص في كتابة كود نظيف وقابل للتوسع والصيانة. حلّل الكود المرفق الذي يحسب رواتب الموظفين باستخدام قوائم متوازية، ثم أعد هيكلته إلى تصميم OOP نظيف ومنظم.

**C – Context (السياق والقيود)**

1. تطبيق مبدأ المسؤولية الواحدة (Single Responsibility Principle)، بحيث تكون لكل فئة مسؤولية واضحة.
2. استخدام الوراثة (Inheritance) لإنشاء أنواع مختلفة من الموظفين.
3. إنشاء صنف أساسي مجرد (Abstract Class) باسم `Employee`.
4. تعريف دالة مجردة باسم `calculate_salary` داخل `Employee`.
5. إنشاء `FullTimeEmployee` و`PartTimeEmployee`.
6. إعادة تعريف `calculate_salary` في كل صنف وفق قاعدة الراتب الخاصة به.
7. تطبيق تعدد الأشكال (Polymorphism) دون شروط `if/else` لتحديد نوع الموظف.
8. تطبيق مبدأ الانفتاح والإغلاق (Open/Closed Principle)، بحيث يمكن إضافة نوع موظف جديد دون تعديل الكود القديم.
9. الحفاظ على قواعد حساب الرواتب والنتائج الأصلية.

**R – References (المراجع)**

قواعد الرواتب:
- دوام كامل: عدد الساعات × 25 + 500.
- دوام جزئي: عدد الساعات × 20.

البيانات:
- Ahmad: `FullTime`، 160 ساعة.
- Sarah: `PartTime`، 80 ساعة.
- Omar: `FullTime`، 150 ساعة.

**E – Evaluate (التقييم)**

تحقق من وجود الصنف المجرد والدالة المجردة، والوراثة وتعدد الأشكال وSRP، ومن النتائج: Ahmad = 4500، Sarah = 1600، Omar = 4250. تحقق أيضاً من إمكانية إضافة نوع جديد، واستخدم اختبارات `assert`.

**I – Iterate (التكرار والتحسين)**

راجع التصميم وتأكد من تطبيق جميع المتطلبات. إذا لم يحقق التصميم أحد المبادئ، حسّنه واشرح التعديلات وأسبابها.

**صيغة الإخراج:** الكود المحسّن كاملاً، جدول مقارنة، واختبارات `assert` مع النتائج المتوقعة.

### 3. الكود المحسّن كاملاً باستخدام OOP

```python
from abc import ABC, abstractmethod


# 1. الصنف الأساسي المجرد
class Employee(ABC):

    def __init__(self, name, hours_worked):
        self.name = name
        self.hours_worked = hours_worked

    @abstractmethod
    def calculate_salary(self):
        pass


# 2. موظف بدوام كامل
class FullTimeEmployee(Employee):

    def calculate_salary(self):
        return self.hours_worked * 25 + 500


# 3. موظف بدوام جزئي
class PartTimeEmployee(Employee):

    def calculate_salary(self):
        return self.hours_worked * 20


# 4. مسؤول عن حساب/عرض رواتب الموظفين
class SalaryCalculator:

    def calculate_all(self, employees):
        for employee in employees:
            salary = employee.calculate_salary()
            print(f"{employee.name}: {salary}")


# 5. إنشاء الموظفين
employees = [
    FullTimeEmployee("Ahmad", 160),
    PartTimeEmployee("Sarah", 80),
    FullTimeEmployee("Omar", 150)
]


# 6. حساب وعرض الرواتب
calculator = SalaryCalculator()
calculator.calculate_all(employees)


# 7. اختبارات النتائج
assert employees[0].calculate_salary() == 4500
assert employees[1].calculate_salary() == 1600
assert employees[2].calculate_salary() == 4250

print("\\nAll tests passed successfully!")
```

النتائج المتوقعة:

```text
Ahmad: 4500
Sarah: 1600
Omar: 4250

All tests passed successfully!
```

### 4. مثال على إضافة نوع موظف جديد

يمكن إضافة صنف جديد دون تعديل الأصناف أو الدوال القديمة:

```python
class Freelancer(Employee):

    def calculate_salary(self):
        return self.hours_worked * 30


employees.append(Freelancer("Ali", 100))

assert employees[3].calculate_salary() == 3000
```

### 5. جدول المقارنة

| وجه المقارنة | التصميم القديم | التصميم الجديد |
|---|---|---|
| تخزين البيانات | قوائم متوازية | كائنات مستقلة |
| تنظيم الموظفين | بيانات موزعة بين قوائم | كل موظف كائن متكامل |
| الوراثة (Inheritance) | غير موجودة | موجودة |
| الصنف المجرد (Abstraction) | غير موجود | `Employee` صنف مجرد |
| تعدد الأشكال (Polymorphism) | غير موجود | موجود عبر `calculate_salary` |
| حساب الرواتب | باستخدام `if/else` | باستخدام Method Overriding |
| المسؤولية الواحدة (SRP) | مسؤوليات متداخلة | مسؤوليات موزعة بين الأصناف |
| الانفتاح والإغلاق (OCP) | إضافة نوع جديد تتطلب تعديل المنطق | يمكن إضافة صنف جديد |
| الاختبارات | غير موجودة في الكود الأصلي | استخدام `assert` |
| قابلية التوسع | محدودة | أفضل وأسهل للتوسع |

### 6. التقييم والتحسين (Evaluate → Iterate)

- استُبدلت القوائم المتوازية بكائنات موظفين.
- أُنشئ `Employee` كصنف أساسي مجرد باستخدام `ABC` و`abstractmethod`.
- طُبقت الوراثة وإعادة تعريف `calculate_salary`.
- طُبق تعدد الأشكال؛ إذ يتعامل `SalaryCalculator` مع أنواع الموظفين بالطريقة نفسها دون فحص نوع الموظف.
- فُصل عرض الرواتب عن تمثيل الموظف وحساب راتبه.
- حُوفظ على النتائج الأصلية، وأضيفت اختبارات `assert`.
- أُضيف مثال `Freelancer` لتوضيح قابلية التوسع.


# Prompt Battle – Week 01


## الـ Prompt النهائي

أنت مهندس برمجيات خبير في Python ومعالجة البيانات الضخمة (Big Data Processing)، ومتخصص في تحسين أداء الخوارزميات.

اكتب برنامج Python يقرأ ملفاً نصياً يحتوي على حوالي 1,000,000 رابط URL، ويستخرج أسماء النطاقات (Domains) الفريدة، ويحسب عدد مرات ظهور كل نطاق، ثم يعرض النتائج مرتبة تنازلياً من الأكثر تكراراً إلى الأقل.

### المتطلبات والقيود

1. **الأداء ومعالجة الملف:**
   - اقرأ الملف سطراً بسطر (Line by Line) باستخدام `with open`، ولا تحمّل الملف كاملاً إلى الذاكرة.
   - استخدم `collections.Counter` لتجميع عدد مرات تكرار النطاقات.
   - اجعل المرور على الروابط مرة واحدة قدر الإمكان، بمتوسط تعقيد زمني `O(N)` لمرحلة القراءة والعد.
   - لا تنسَ أن ترتيب النتائج يضيف تعقيداً زمنياً قدره `O(U log U)`، حيث `U` هو عدد النطاقات الفريدة.

2. **استخراج النطاق وتوحيده (Normalization):**
   - استخدم `urllib.parse.urlsplit` لتحليل الروابط واستخراج اسم المضيف (Hostname).
   - اعتبر `http` و`https` متكافئين؛ أي لا تنشئ نطاقين مختلفين بسبب اختلاف البروتوكول.
   - حوّل اسم المضيف إلى أحرف صغيرة (Lowercase).
   - احذف البادئَين `www.` و`m.` من بداية اسم المضيف فقط، ويمكن تكرار الإزالة إذا ظهر أكثر من بادئ.
   - حافظ على النطاقات الفرعية الأخرى ذات المعنى، مثل `docs.python.org`، ولا تحذفها.
   - تجاهل المسار (Path) والاستعلام (Query Parameters) والجزء اللاحق `Fragment` عند حساب النطاق.

3. **التعامل مع الأخطاء:**
   - تجاهل الأسطر الفارغة.
   - تجاهل الروابط غير الصالحة أو التي لا تحتوي على Hostname يمكن استخراجه.
   - لا تسمح لرابط غير صالح بإيقاف معالجة بقية الملف.

4. **النتائج:**
   - اعرض كل نطاق مرة واحدة مع عدد مرات ظهوره.
   - رتّب النتائج تنازلياً حسب عدد التكرارات.
   - عند تساوي عدد التكرارات، رتّب النطاقات أبجدياً لضمان ثبات النتائج.
   - وضّح عدد الروابط التي تم تجاهلها إن أمكن.

5. **الاختبار والتوثيق:**
   - أضف اختبارات باستخدام `assert` للتحقق من:
     - توحيد `http` و`https`.
     - إزالة `www.` و`m.`.
     - الحفاظ على النطاقات الفرعية مثل `docs.python.org`.
     - تجاهل الروابط الفارغة وغير الصالحة.
     - ترتيب النتائج بشكل صحيح.
   - استخدم مكتبات Python القياسية فقط.
   - اشرح الكود باختصار، واذكر التعقيد الزمني والمساحي لكل مرحلة.

### شكل الإجابة المطلوب

قدّم الإجابة بالترتيب التالي:
1. كود Python كامل وقابل للتشغيل.
2. شرح مختصر لآلية العمل.
3. جدول يوضح التعقيد الزمني والمساحي.
4. اختبارات `assert` مع توضيح ما تتحقق منه.
5. مثال على شكل المخرجات .
