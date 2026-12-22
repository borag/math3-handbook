---
title: En iyi fiyat
source: content/S15-polynomials-and-quadratic-equations/10-max-min/04-mm-best-price.md
source_hash: "e70a059e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir okul kulübü bir fuarda bardakla meyve suyu satıyor. Yüksek bir fiyat her bardaktan çok para getirir ama az alıcı çeker. Düşük bir fiyat çok alıcı çeker ama her bardaktan az para getirir. İkisinin arasında bir yerde en iyi fiyat vardır. Parayı madenî paralarla sayıyoruz.

## Gelir

Kulüp önceki fuarlardan şunu biliyor: $0 \le p \le 50$ için bardağı $p$ madenî paraya satarsa yaklaşık $100 - 2p$ bardak satıyor. Giren para gelirdir. Gelir, fiyatın satılan bardak sayısıyla çarpımıdır:
$$ R(p) = p(100 - 2p). $$

::: example ex:mm-revenue
En büyük geliri veren fiyatı bulun.

$R$ fonksiyonunun kökleri $0$ ve $50$'dir. Bu yüzden @prop:par-factored-axis gereği tepe noktası $p = 25$ değerindedir. Burada $a = -2 < 0$ olduğu için $R(25) = 25 \cdot 50 = 1250$ madenî para en büyük gelirdir (@fig:mm-revenue içindeki (a) resmi). Bu fiyatta kulüp 50 bardak satar.
:::

::: figure fig:mm-revenue {fig=s15-mm-revenue width=1}
(a) $R(p) = p(100 - 2p)$ geliri ve en yüksek noktası $(25, 1250)$. (b) $(p - 10)(100 - 2p)$ kârı ve en yüksek noktası $(30, 800)$. Meyve suyunun maliyeti en iyi fiyatı yukarı kaydırır.
:::

## Kâr

Meyve suyu kulübe bardak başına 10 madenî paraya mal oluyor. Kâr, gelirden maliyetin çıkarılmasıyla bulunur:
$$ G(p) = p(100 - 2p) - 10(100 - 2p) = (p - 10)(100 - 2p). $$

::: example ex:mm-profit
En büyük kârı veren fiyatı bulun.

$G$ fonksiyonunun kökleri $10$ ve $50$'dir. $p = 10$ iken her bardak hiçbir şey kazandırmaz, $p = 50$ iken de kimse almaz. Tepe noktası tam ortadadır: $p = 30$. En büyük kâr $G(30) = 20 \cdot 40 = 800$ madenî paradır ve 40 bardak satılır (@fig:mm-revenue içindeki (b) resmi).
:::

Bardak başına 10 madenî paralık maliyet, en iyi fiyatı 25'ten 30'a, yani maliyetin yarısı kadar yukarı taşıdı. Bu genel olarak doğrudur.

::: proposition prop:mm-best-price (En iyi fiyat)
$N > 0$, $k > 0$ ve $0 \le c < \frac{N}{k}$ olsun. $p$ fiyatında satışların $N - kp$ olduğunu ve her ürünün maliyetinin $c$ olduğunu varsayın. O hâlde $(p - c)(N - kp)$ kârı en büyük değerini şu fiyatta alır:
$$ p = \frac{1}{2}\left(c + \frac{N}{k}\right), $$
yani maliyetle satışların durduğu fiyatın tam ortasında.
:::

::: proof
Kâr $-k(p - c)\left(p - \frac{N}{k}\right)$ biçimindedir. Bu, baş katsayısı $-k < 0$ ve kökleri $c$ ile $\frac{N}{k}$ olan ikinci dereceden bir fonksiyondur. @prop:par-factored-axis gereği tepe noktası köklerin aritmetik ortalamasındadır ve @thm:mm-quadratic-extreme gereği tepe noktası en büyük değeri verir.
:::

$c = 0$ için kâr gelire eşittir ve en iyi fiyat $\frac{N}{2k}$ olur. $c$ maliyeti buna $\frac{c}{2}$ ekler. Yani satıcı maliyetin yarısını alıcıya yansıtır, tamamını değil.

## Adım sayısı bir tam sayı

::: example ex:mm-cinema
Bir sinema bilet için 50 madenî para istiyor ve günde 300 izleyicisi var. Bir ankete göre fiyattaki her 5 madenî paralık artış 20 izleyici kaybettiriyor. Fiyat yalnızca 5 madenî paralık adımlarla değişiyor. Hangi fiyat en büyük geliri verir?

$n$ adım sonra fiyat $50 + 5n$, izleyici sayısı $300 - 20n$ olur. Gelir şudur:
$$ R(n) = (50 + 5n)(300 - 20n) = 100(10 + n)(15 - n). $$
Kökler $-10$ ve $15$'tir, bu yüzden tepe noktası $n = 2.5$ değerindedir. Ama $n$ bir tam sayı olmalıdır. $n = 2$ ile $n = 3$ eksene aynı uzaklıktadır, bu yüzden buradaki değerler eşittir: $100 \cdot 12 \cdot 13 = 100 \cdot 13 \cdot 12 = 15\,600$ madenî para. 60 madenî para ve 65 madenî para fiyatlarının ikisi de en büyük geliri verir (@fig:mm-cinema).
:::

::: figure fig:mm-cinema {fig=s15-mm-cinema width=0.8}
Sinemanın 5 madenî paralık $n$ adım sonraki geliri. Yalnızca tam sayı $n$ değerlerine izin verilir (noktalar). Parabolün tepe noktası $n = 2.5$ değerindedir. Bu nokta, gelirleri eşit olan iki izinli adımın arasındadır.
:::

::: pitfall pit:mm-round
Değişken bir tam sayı olmak zorundaysa tepe noktasını körü körüne yuvarlamayın. Tepe noktasının iki yanındaki tam sayıları karşılaştırın. Eksene daha yakın olan kazanır, ikisi de eşit yakınlıktaysa ikisi de kazanır.
:::

::: check chk:mm-best-price
1. $p$ fiyatında bir dükkân $200 - 4p$ şapka satıyor. En büyük geliri veren fiyatı ve geliri bulun.
2. 1\. sorudaki şapkalar dükkâna tanesi 20 madenî paraya mal oluyor. Kâr için en iyi fiyatı @prop:mm-best-price ile bulun.
3. Bir otobüs gezisi, 20 öğrencinin her biri için 30 madenî para tutuyor. Fazladan her öğrenci için herkesin fiyatı 1 madenî para düşüyor. Kaç öğrenci otobüs şirketine en büyük geliri verir?
:::
