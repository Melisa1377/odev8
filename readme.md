[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/ldut4L8y)
# Ödev 8: Temel JavaScript

Boş bir HTML sayfası oluşturacak ve bu sayfaya bir JavaScript dosyası bağlayacaksınız. JavaScript dosyası içinde aşağıdaki görevleri sırasıyla gerçekleştireceksiniz. Her görevin çıktısını `console.log()` ile konsola yazdıracaksınız.

## Değişken tanımlama
Aşağıdaki değişkenleri tanımlayın ve her birini console.log() ile yazdırın:

| Değişken Adı | Değer | Tip |
| --- | --- | --- |
| `ogrenciAdi` | Kendi adınız | string |
| `ogrenciNo` | Öğrenci numaranız | string veya number |
| `dogumYili` | Doğum yılınız | number |
| `bolum` | "Bilgisayar Mühendisliği" | string |
| `mezunMu` | false | boolean |
| `notOrtalamasi` | 0 | number |

## typeof ile Tip Kontrolü
Görev 1'de tanımladığınız tüm değişkenlerin tiplerini `typeof` kullanarak konsola yazdırın.

## Yaş Hesaplama
* `dogumYili` değişkenini kullanarak `yas` adında bir değişken oluşturun ve yaşı hesaplayın.
* Hesaplanan yaşı konsola yazdırın.
## Yaşa Göre Koşullar (if-else)
`yas` değişkenini kullanarak aşağıdaki koşulları yazın ve sonucu konsola yazdırın:

| Yaş Aralığı | Çıktı |
| --- | --- |
| 0-6 | "Bebek / Okul öncesi" |
| 7-14 | "İlköğretim çağı" |
| 15-18 | "Lise çağı" |
| 19-25 | "Üniversite çağı" |
| 26-40 | "Genç yetişkin" |
| 41-65 | "Yetişkin" |
| 65+ | "Emeklilik çağı" |
| Geçersiz yaş | "Geçersiz yaş değeri" |

## Truthy / Falsy Kontrolü (15 Puan)
```javascript
let deger1 = "";
let deger2 = "JavaScript";
let deger3 = 0;
let deger4 = 42;
let deger5 = null;
let deger6 = "0";
let deger7 = [];
let deger8 = {};
```

## Switch-Case ile Ay Bulma
`ayNo` adında bir değişken tanımlayın ve 1-12 arasında bir sayı atayın. Bu sayıya göre switch-case kullanarak ayın adını konsola yazdırın.

## Ödevin Yapısı
```
odev8/
│
├── index.html          # Boş HTML sayfası
├── script.js           # Tüm JavaScript kodları
└── README.md           # Ödev açıklaması
```

## `index.html`
```html
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ödev 8 - JavaScript Temelleri</title>
</head>
<body>
    <h1>JavaScript Temelleri Ödevi</h1>
    <p>Bu sayfada görsel bir içerik bulunmamaktadır.</p>
    <p>Tüm çıktılar tarayıcı konsolunda görüntülenecektir.</p>
    <hr>
    <p><strong>Nasıl görmek için:</strong></p>
    <ul>
        <li>Sağ tık → İncele (veya F12)</li>
        <li>Console sekmesine tıklayın</li>
    </ul>

    <!-- JavaScript dosyasını bağlama -->
    <script src="script.js"></script>
</body>
</html>
```
