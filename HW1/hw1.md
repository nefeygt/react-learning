# React Öğrenme Yolculuğu - Ödev 1

## 1. react öncelikle gönderdiğim sayfa react.dev oku
**Notlar / Cevaplar:**
okudum dayı notlar spesifik başlıklarda
<br>
<br>

---

## 2. vite ile proje oluşturulacak
**Notlar / Cevaplar:**
<!-- Buraya notlarını alabilirsin -->
<br>
<br>

---

## 3. props, component nedir öğren
**Notlar / Cevaplar:**
component ve element aynı şey değil, componentlar elementlerden oluşuyor
<br>
<br>

---

## 4. jsx nedir öğrenilecek
**Notlar / Cevaplar:**
1)  JSX şu -> const element = <h1>Hello, world!</h1>;
    reactta jsx zorunlu olmasa da best practice olarak kullanılıyor

    normal js variableları jsx içinde böyle {} içinde kullanılıyor:
    const name = 'Josh Perez';
    const element = <h1>Hello, {name}</h1>;

    böyle parantezli daha okay
    const element = (
        <h1>
            Hello, {formatName(user)}!
        </h1>
    );

    Since JSX is closer to JavaScript than to HTML, React DOM uses camelCase property naming convention instead of HTML attribute names.
    For example, class becomes className in JSX, and tabindex becomes tabIndex.
<br>
2)  Rendering diye bir olay var:
    const root = ReactDOM.createRoot(
        document.getElementById('root')
    );
    const element = <h1>Hello, world</h1>;
    root.render(element);
    elementler jsxle yazıldıktan sonra böyle renderlanıyor ama bir kere render yapılıyor genelde -> In practice, most React apps only call root.render() once. In the next sections we will learn how such code gets encapsulated into stateful components.
    bu render olayı tekrar yapıldı diyelim, sadece değişen yerler güncelleniyor sayfada o yüzden efficient
<br>
<br>

---

## 5. reactta state nedir öğren
**Notlar / Cevaplar:**
<!-- Buraya notlarını alabilirsin -->
<br>
<br>

---

## 6. hook nedir
**Notlar / Cevaplar:**
<!-- Buraya notlarını alabilirsin -->
<br>
<br>

---

## 7. react function componentlerde life cyclelar nelerdir
**Notlar / Cevaplar:**
<!-- Buraya notlarını alabilirsin -->
<br>
<br>

---

## 8. useState, useEffect hookları öğrenecek
**Notlar / Cevaplar:**
<!-- Buraya notlarını alabilirsin -->
<br>
<br>

---

## 9. custom hook nedir nasıl yazılır
**Notlar / Cevaplar:**
<!-- Buraya notlarını alabilirsin -->
<br>
<br>

---

## 10. axios nedir nasıl kullanılır buna bak
**Notlar / Cevaplar:**
<!-- Buraya notlarını alabilirsin -->
<br>
<br>

---

## 11. strict mode nedir nasıl kullanılır
**Notlar / Cevaplar:**
<!-- Buraya notlarını alabilirsin -->
<br>
<br>

---

## 12. reactın hikayesi nedir, neden geçildi, jsxle niye dalga geçtiler gerizekalılar, js içine html mi yazılır
**Notlar / Cevaplar:**
<!-- Buraya notlarını alabilirsin -->
<br>
<br>

---

## 13. hangi firma reactla bütün uygulamalrını güncelliyor sonra herkes seviyor
**Notlar / Cevaplar:**
<!-- Buraya notlarını alabilirsin -->
<br>
<br>
