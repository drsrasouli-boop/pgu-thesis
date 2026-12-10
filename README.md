<div align="center">

# 🎓 pgu-thesis

**قالب لاتک پایان‌نامه — دانشگاه خلیج فارس**  
**LaTeX Thesis Template — Persian Gulf University**

<br>

[![Made with LaTeX](https://img.shields.io/badge/Made%20with-LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)](https://www.latex-project.org/)
[![XeLaTeX](https://img.shields.io/badge/Compiler-XeLaTeX-4B0082?style=for-the-badge)](https://www.tug.org/texlive/)
[![Persian](https://img.shields.io/badge/Language-Persian-F05A3C?style=for-the-badge)](https://fa.wikipedia.org/wiki/زبان_فارسی)
[![License](https://img.shields.io/badge/License-MIT-D7A01E?style=for-the-badge)](LICENSE)

<br>

<img src="https://img.shields.io/badge/Status-Active-00A05A?style=flat-square" />
<img src="https://img.shields.io/badge/Version-1.0-blue?style=flat-square" />
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" />

<br><br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=008080&height=100&section=header&text=Welcome%20to%20pgu-thesis&fontSize=40&fontColor=ffffff" width="100%"/>

</div>

---

<div dir="rtl" align="right">

## 🚀 شروع سریع

برای شروع کار با این قالب، مراحل زیر را به ترتیب دنبال کنید:

### ۱️⃣ نصب توزیع تک‌لایو (TeX Live)
آخرین نسخهٔ **TeX Live** را از آدرس زیر دانلود و نصب کنید:

<p align="center">
  <a href="https://www.tug.org/texlive/windows.html">
    <img src="https://img.shields.io/badge/Download-TeX_Live-008080?style=for-the-badge&logo=latex&logoColor=white" alt="Download TeX Live">
  </a>
</p>

> 💡 **راهنمای نصب:** پس از ورود به صفحهٔ بالا، روی لینک **`install-tl-windows.exe`** کلیک کنید. این فایل هم عملیات **دانلود** و هم **نصب** را به‌صورت خودکار انجام می‌دهد.  
> ⏳ **توجه:** بسته به نوع سیستم و سرعت اینترنت شما، این فرآیند ممکن است بین **۱ تا ۴ ساعت** به طول بیانجامد. لطفاً تا پایان نصب صبور باشید.

### ۲️⃣ نصب ویرایشگر TeXstudio
ویرایشگر **TeXstudio** را از آدرس زیر دریافت و نصب کنید:

<p align="center">
  <a href="https://www.texstudio.org/">
    <img src="https://img.shields.io/badge/Download-TeXstudio-4B0082?style=for-the-badge&logo=texstudio&logoColor=white" alt="Download TeXstudio">
  </a>
</p>

### ۳️⃣ تنظیم کامپایلر در TeXstudio (بسیار مهم ⚠️)
پس از نصب TeXstudio، حتماً مراحل زیر را برای اجرای صحیح قالب انجام دهید:
> 1. از منوی بالا به مسیر **Options ← Configure TeXstudio** بروید.
> 2. از ستون سمت چپ، گزینهٔ **Build** را انتخاب کنید.
> 3. در بخش **Default Compiler**، مقدار آن را روی **XeLaTeX** قرار دهید.
> 4. تنظیمات را ذخیره کنید.

<div align="center">
  <img src="https://img.shields.io/badge/⚠️_Warning-Configure_the_Compiler-red?style=for-the-badge" />
  <br>
  <sub style="color: #cc0000; font-weight: bold;">⚠️ عدم تنظیم کامپایلر باعث بروز خطا می‌شود</sub>
</div>

### ۴️⃣ تست اولیه (Hello World) — بسیار مهم ⚠️
حالا که کامپایلر روی **XeLaTeX** تنظیم شده است، یک فایل سادهٔ تست ایجاد کرده و آن را کامپایل کنید:
> 1. یک فایل جدید در TeXstudio باز کنید.
> 2. کد زیر را در آن کپی کنید:
> ```latex
> \documentclass{article}
> \begin{document}
> Hello World!
> \end{document}
> ```
> 3. دکمهٔ **Build & View** (یا F5) را بزنید.
> 4. اگر خروجی PDF با موفقیت نمایش داده شد، به مرحلهٔ بعد بروید. در غیر این صورت، ابتدا مشکل نصب TeX Live یا تنظیمات را برطرف کنید.

<div align="center">
  <img src="https://img.shields.io/badge/⚠️_Warning-Test_Hello_World-red?style=for-the-badge" />
  <br>
  <sub style="color: #cc0000; font-weight: bold;">⚠️ در صورت موفقیت در تست، ادامه دهید</sub>
</div>

### ۵️⃣ دریافت قالب
قالب کامل را از این مخزن دریافت کنید:

<p align="center">
  <a href="https://github.com/drsrasouli-boop/pgu-thesis">
    <img src="https://img.shields.io/badge/Get_Template-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Get Template">
  </a>
</p>

### ۶️⃣ انتخاب نسخه و اجرا
در ادامه، بر اساس نیاز خود یکی از دو نسخهٔ **با نصب فونت** یا **بدون نصب فونت** را انتخاب کنید (توضیحات در بخش بعدی).

</div>

---

<div dir="ltr" align="left">

## 🚀 Quick Start

To get started with this template, follow these steps:

### 1️⃣ Install TeX Live
Download and install the latest **TeX Live** distribution:

<p align="center">
  <a href="https://www.tug.org/texlive/windows.html">
    <img src="https://img.shields.io/badge/Download-TeX_Live-008080?style=for-the-badge&logo=latex&logoColor=white" alt="Download TeX Live">
  </a>
</p>

### 2️⃣ Install TeXstudio
Download and install the **TeXstudio** editor:

<p align="center">
  <a href="https://www.texstudio.org/">
    <img src="https://img.shields.io/badge/Download-TeXstudio-4B0082?style=for-the-badge&logo=texstudio&logoColor=white" alt="Download TeXstudio">
  </a>
</p>

### 3️⃣ Configure Compiler in TeXstudio (Crucial ⚠️)
After installing TeXstudio, make sure to follow these steps for proper template execution:
> 1. Go to **Options ← Configure TeXstudio** from the top menu.
> 2. Select **Build** from the left sidebar.
> 3. Set the **Default Compiler** to **XeLaTeX**.
> 4. Save the settings.

<div align="center">
  <img src="https://img.shields.io/badge/⚠️_Warning-Failure_to_set_compiler_will_cause_errors-red?style=for-the-badge" />
</div>

### 4️⃣ Initial Test (Hello World) — Crucial ⚠️
Now that the compiler is set to **XeLaTeX**, create a simple test file and compile it:
> 1. Open a new file in TeXstudio.
> 2. Copy the following code into it:
> ```latex
> \documentclass{article}
> \begin{document}
> Hello World!
> \end{document}
> ```
> 3. Press the **Build & View** button (or F5).
> 4. If the PDF output is displayed successfully, proceed to the next step. Otherwise, fix the TeX Live installation or settings first.

<div align="center">
  <img src="https://img.shields.io/badge/⚠️_Warning-Test_Hello_World-red?style=for-the-badge" />
</div>

### 5️⃣ Get the Template
Download the complete template from this repository:

<p align="center">
  <a href="https://github.com/drsrasouli-boop/pgu-thesis">
    <img src="https://img.shields.io/badge/Get_Template-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Get Template">
  </a>
</p>

### 6️⃣ Choose Your Version & Run
Next, choose either the **Requires Font Installation** or **No Font Installation** version based on your needs (see below).

</div>

---

<div dir="rtl" align="right">

## 🌟 دربارهٔ پروژه

**pgu-thesis** یک قالب رسمی و کامل لاتک برای نگارش **پروژه، پایان‌نامه و رساله** در **دانشگاه خلیج فارس** است.
این مخزن شامل فایل‌های سبک، فونت‌های ضروری، مستندات و نمونه‌های آماده است تا دانشجویان بتوانند بدون دغدغهٔ تنظیمات، روی محتوای علمی خود تمرکز کنند.

<div align="center">
  <br>
  <b>✨ طراحی مدرن · ساختار استاندارد · پشتیبانی کامل از فارسی · سازگار با XeLaTeX ✨</b>
  <br><br>
</div>

</div>

<div dir="ltr" align="left">

## 🌟 About

**pgu-thesis** is an official, complete LaTeX template for writing **projects, Master's theses, and PhD dissertations** at **Persian Gulf University**.
It ships with style files, required fonts, documentation, and ready-to-use samples — so you can focus on your research, not on formatting.

<div align="center">
  <br>
  <b>✨ Modern design · Standard structure · Full Persian support · XeLaTeX-ready ✨</b>
  <br><br>
</div>

</div>

---

<div dir="rtl" align="right">

## ⚙️ دو نسخهٔ استایل

این قالب دو نسخهٔ متفاوت ارائه می‌دهد که بسته به نوع استفادهٔ شما طراحی شده‌اند:

<table align="center" width="100%">
  <tr>
    <th width="50%" align="center">
      <h3>🔹 نسخه ۱: نیازمند نصب فونت</h3>
      <p><b>مناسب برای کسانی که پروژه‌های لاتک دیگری نیز اجرا می‌کنند.</b></p>
    </th>
    <th width="50%" align="center">
      <h3>🔸 نسخه ۲: بدون نیاز به نصب فونت</h3>
      <p><b>مناسب برای کسانی که تنها می‌خواهند همین استایل را اجرا کنند.</b></p>
    </th>
  </tr>
  <tr>
    <td align="right" valign="top">
      <ul>
        <li>فونت‌های اختصاصی (مانند <b>Vazirmatn</b>، <b>Sahel</b>، <b>Samim</b>) به‌صورت <b>سیستمی</b> نصب می‌شوند.</li>
        <li>این فونت‌ها برای سایر پروژه‌های لاتک شما نیز قابل استفاده خواهند بود.</li>
        <li>ظاهر کاملاً حرفه‌ای و استاندارد مطابق با نیازهای دانشگاه.</li>
        <li>نیازمند یک‌بار نصب فونت‌ها از پوشهٔ <code>necessary fonts.zip</code>.</li>
      </ul>
      <div align="center">
        <img src="https://img.shields.io/badge/⚠️_Note-Global_Font_Usage-yellow?style=for-the-badge" />
        <br>
        <sub style="color: #b38600;">⚠️ استفاده سراسری از فونت‌ها</sub>
      </div>
    </td>
    <td align="right" valign="top">
      <ul>
        <li>فونت‌ها همراه خود قالب ارائه می‌شوند و نیازی به نصب سیستمی ندارند.</li>
        <li>اجرای سریع و بدون هیچ پیش‌نیاز اضافی.</li>
        <li>مناسب برای تست، پیش‌نویس یا کاربرانی که نمی‌خواهند سیستم خود را تغییر دهند.</li>
      </ul>
      <div align="center">
        <img src="https://img.shields.io/badge/💡_Note-No_System_Changes-blue?style=for-the-badge" />
        <br>
        <sub style="color: #0066cc;">💡 بدون دستکاری سیستم</sub>
      </div>
    </td>
  </tr>
</table>

</div>

<div dir="ltr" align="left">

## ⚙️ Two Style Versions

This template offers two versions designed based on your usage:

<table align="center" width="100%">
  <tr>
    <th width="50%" align="center">
      <h3>🔹 Version 1: Requires Font Installation</h3>
      <p><b>Best for users who also run other LaTeX projects.</b></p>
    </th>
    <th width="50%" align="center">
      <h3>🔸 Version 2: No Font Installation Required</h3>
      <p><b>Best for users who only want to run this specific style.</b></p>
    </th>
  </tr>
  <tr>
    <td align="left" valign="top">
      <ul>
        <li>Dedicated fonts (e.g., <b>Vazirmatn</b>, <b>Sahel</b>, <b>Samim</b>) are installed <b>system-wide</b>.</li>
        <li>These fonts will also be available for your other LaTeX projects.</li>
        <li>Fully professional and standard appearance matching university requirements.</li>
        <li>Requires a one-time installation of fonts from the <code>necessary fonts.zip</code> folder.</li>
      </ul>
      <div align="center">
        <img src="https://img.shields.io/badge/⚠️_Note-Global_font_usage-yellow?style=for-the-badge" />
      </div>
    </td>
    <td align="left" valign="top">
      <ul>
        <li>Fonts are bundled with the template — no system installation needed.</li>
        <li>Quick start with no extra prerequisites.</li>
        <li>Ideal for testing, drafts, or users who prefer not to modify their system.</li>
      </ul>
      <div align="center">
        <img src="https://img.shields.io/badge/💡_Note-No_system_changes-blue?style=for-the-badge" />
      </div>
    </td>
  </tr>
</table>

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=008080&height=3&width=100%" width="100%"/>

<br><br>

### 👨‍🏫 تهیه و تنظیم

<p align="center">
  <b>دکتر سعید رسولی</b><br>
  <i>دانشیار گروه ریاضی دانشگاه خلیج فارس بوشهر</i>
</p>

<br>

### ✍️ Prepared & Arranged By

<p align="center">
  <b>Dr. Saeed Rasouli</b><br>
  <i>Associate Professor of Mathematics at Persian Gulf University, Bushehr</i>
</p>

<br><br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=008080&height=100&section=footer" width="100%"/>

<br>

**Made with ❤️ for Persian Gulf University Students**

</div>
