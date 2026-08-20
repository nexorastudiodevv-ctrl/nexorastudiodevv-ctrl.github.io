# MegaBit WiFi - الموقع على الدومين الرئيسي (Root)

## الفرق عن المرة اللي فاتت
اسم المستودع هنا لازم يكون **بالظبط**:
```
nexorastudiodevv-ctrl.github.io
```
لو الاسم مختلف عن كده ولو بحرف واحد، GitHub Pages مش هيتعرف عليه كـ "مستودع المستخدم الرئيسي"، وهيتعامل معاه كمستودع عادي فيه مسار فرعي.

## خطوات النشر

1. روح على GitHub وأنشئ مستودع (Repository) جديد باسم:
   `nexorastudiodevv-ctrl.github.io`
   (لازم يكون Public)

2. ارفع الملفين دول (`index.html` و `app-ads.txt`) في جذر المستودع مباشرة:

```bash
cd root-site
git init
git add .
git commit -m "Initial commit - MegaBit WiFi root site"
git remote add origin https://github.com/nexorastudiodevv-ctrl/nexorastudiodevv-ctrl.github.io.git
git branch -M main
git push -u origin main
```

3. روح **Settings → Pages** في نفس المستودع، وتأكد إن:
   - Source: **Deploy from a branch**
   - Branch: **main** / **(root)**

4. استنى شوية (عادة أقل من 5 دقايق مع المستودعات من النوع ده)، وهيبقى الموقع شغال على:
   `https://nexorastudiodevv-ctrl.github.io/`

5. تحقق إن الملف شغال مباشرة:
   `https://nexorastudiodevv-ctrl.github.io/app-ads.txt`

## بعد كده

- **مستودع megabitwifi-site القديم**: سيبه زي ما هو، مش هيأثر على حاجة، أو احذفه لو عايز.
- **رابط الموقع في Google Play**: لازم يكون بالظبط:
  `https://nexorastudiodevv-ctrl.github.io`
  (من غير أي مسار زيادة بعده)
- **AdMob**: بعد ما تتأكد إن app-ads.txt شغال على الرابط الجديد، ارجع لصفحة "إثبات ملكية التطبيق" واضغط "البحث عن تحديثات" — جوجل بياخد وقت (لحد يوم أحيانًا) عشان يعيد الفحص.

⚠️ ملحوظة: لو عندك مستودع تاني اسمه `nexorastudiodevv-ctrl.github.io` بالفعل، مينفعش يبقى عندك اتنين بنفس الاسم — كل حساب على GitHub بياخد مستودع واحد بس من النوع ده.
