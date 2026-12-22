---
title: "Mauna Loa'da karbondioksit"
source: content/P4-stochastic-processes/09-gaussian-processes/01-gpr-opening.md
source_hash: "8ff5ddfe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

NOAA'nın `co2_mm_mlo.txt` dosyası her ay için, ppm cinsinden, tek bir ortalama içerir [@noaagml2026]. $814$ değerinin ilki, Mart 1958 için $315.71$, sonuncusu ise Aralık 2025 için $427.49$'dur. Eksik aylar ara değerlerle doldurulmuştur ve Aralık 2022'den 4 Temmuz 2023'e kadarki değerler yakındaki Maunakea'da ölçülmüştür. Düzey yükselir, üstelik şimdi 1960'takinden daha hızlı. Her yılın mevsimsel bir bileşeni vardır: 2025'te en yüksek değer mayıstaki $430.51$, en düşük değer eylüldeki $424.37$ idi.

Bir formül ikisini de taklit edebilir. Zamana göre bir parabol ile on iki ayın her biri için birer sabit alın ve bunları en küçük karelerle Aralık 2015'e kadarki $694$ değere uydurun. 2016'dan 2025'e kadarki $120$ ay için öngörüleri ortalama $2.03$ ppm düşük kalır. Formül bu konuda hiçbir uyarı vermez.

Bunun yerine değerleri bir $(X_t)$ sürecinin tek bir yolu olarak alır ve herhangi iki değerin birbiriyle nasıl ilişkili olduğunu betimleriz. Birbirine yakın $s$ ve $t$ anlarındaki değerler hemen hemen eşittir. Aralarında tam sayıda yıl bulunan değerler mevsimin aynı noktasındadır. İki ifade de $\operatorname{Cov}(X_s, X_t) = K(s, t)$ hakkındadır; bu, $s - t$ küçük olduğunda büyük, $s - t = 1$ yılda da yarım yıldakinden büyük olmalıdır.

Süreç bir Gauss süreciyse, ortalaması ve $K$ fonksiyonu onun bütün sonlu boyutlu dağılımlarını belirler. Geçmiş değerler verildiğinde gelecekteki bir değerin dağılımı yine normaldir; ortalaması ve varyansı ise tek bir doğrusal sistem çözülerek bulunur. Varyans bandı verir. $\%95$'lik dürüst bir bant, sonraki her değeri $0.95$ olasılıkla içerir.

Bu planın üç soruya yanıt bulması gerekir (@fig:gpr-map).

- Hangi $K$ fonksiyonlarına izin vardır? Kısım 9.2 koşulu verir, Kısım 9.3 ise yalnızca $s - t$'ye bağlı olan bütün sürekli fonksiyonları betimler.
- Yollar neye benzer ve hangi süreçlerin belleği kısadır? Kısım 9.4-9.6, Ornstein-Uhlenbeck sürecini, Brown köprüsünü ve kesirli Brown hareketini inceler ve bir yolu seriye açar.
- Veriye nasıl koşullar ve $K$'yi nasıl seçeriz? Kısım 9.7 ikisini de Mauna Loa için yapar, Kısım 9.8 ise sonucu C5'e bağlar.

::: figure fig:gpr-map {fig=p4-gpr-map width=1.0}
Bölüm. Bir ok, bir sonuçtan onu kullanan bir sonuca gider.
:::

::: check chk:gpr-opening
1. Biri, $|s - t| \le 1$ için $K(s, t) = 1$, öteki durumlarda $K(s, t) = 0$ fonksiyonunu öneriyor. $0$, $1$, $2$ anlarını alın ve bir çelişki bulun.
2. Bir modelin 2015'e kadarki veriyle uyuşması, 2025 için bandına güvenmenin neden bir gerekçesi değildir?
:::
