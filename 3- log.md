خوب در این بخش میخوام درمورد دستور گیت لاگ اشنا بشم



خوب میای اون پروژت رو یکم یه چنتا تغییراتی انجام میدی



&#x20;بعدی یه git status که بگیری 



بهمون میگه Changes not staged for commit: یعنی پروژتون رو تغییر دادین



خوب طبق روال قبلی با دستور git  add  (و بعدش اسم پروژه )باید پروژه رو add کنیم





فک کن مثلا تو اوردی بجای یکی دو تا پروژه حدود مثلا صد تا پروژه رو تغییر دادی بعد بخایی یکی یکی add  کنی خسته میشی میتونی از . استفاده کنی که برات همه اون پروژه هارو add میکنه 

دستورش :

git add .



بعد git status  رو بزنی میگه : Changes not staged for commit: 

یعنی پروژتون add  شده 



خوب فرض کن ما از این تغییراتی که انجام دادیم راضی نیستیم  و پشیمون شدیم و میخوای برگردی حالت قبلی

از دستور git restore --staged <file>...

استفاده میکنی برای مثال:

git restore --staged code-test.py



و اگه بعدش git status بگیری میگه که : Changes not staged for commit:

&#x20; (use "git add <file>..." to update what will be committed)

&#x20; (use "git restore <file>..." to discard changes in working directory)

&#x20;       modified:   code-test.py



یعنی از حالت استیج بیرون اومده



خوب حالا تغییراتتو انجام دادی باز میری add و commit میکنی و بهتون میگه :  1 file changed, 1 insertion(+)
یعنی یک فایل و یک تغییر رو کامیت کردید(که همون فایله است که تغییر کرده )




حاجی یه سوال بخوایی این کامیت های که انجام میدی رو ببینی باید چیکار کنی؟

\-باید دستور git log روبزنی



&#x20;وبرای مثال : PS Z:\\desktop\\test-git> git log

commit 8ee2e0c55f93dccbee576436d4ec8d92912b1c5d (HEAD -> master)

Author: sajad <sajadghadimi1390@gmail.com>

Date:   Mon Dec 21 19:00:07 2026 +0330



&#x20;   code



commit c361cc1cd27bf9d18cbe7d4e65e4fb8ff50856e0

Author: sajad <sajadghadimi1390@gmail.com>

Date:   Mon Dec 21 18:44:01 2026 +0330



&#x20;   ...



commit 1030233f8efae04fbd8cb0e33b2bc9df5498f39f

Author: sajad <sajadghadimi1390@gmail.com>

Date:   Sat Dec 19 19:26:01 2026 +0330



همه چی رو برامون زیرو رو میکنه و میگه 





حالا این گیت لاگ اپشن های هم داره

&#x20;مثلا :git log --oneline

که کارش اینه همون کاره بالایی رو میکنه ولی تک خط که یکم فضا پر نکنه



یکی دیگه هم که داره اینه : git log --stat

که بازم همون کاره گیت لاگ رو میکن ولی یکم بیشتر توضیح میده





خوبه اگه گیت لاگ رو بزنی تویه جواب یه جا مینویسه  HEADکارش چیه میاد اخرین کامیتی که انجام دادی رو نشون میده 



اینم از این قسمت 

خدا یا شکرت
