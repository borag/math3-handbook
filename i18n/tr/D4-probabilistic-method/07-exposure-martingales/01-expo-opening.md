---
title: "Bir sayım beklenen değerinden ne kadar uzaktır?"
source: content/D4-probabilistic-method/07-exposure-martingales/01-expo-opening.md
source_hash: "64715348"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 3, bir sayımın beklenen değerine uzaklığını varyansla sınırladı. Chebyshev eşitsizliği $\mathbb{P}(|X - \mathbb{E}X| \ge t) \le \mathrm{Var}(X)/t^2$ verir; bu, $t^{-2}$ gibi azalan bir kuyruktur. Rastgele çizgelerdeki birçok sayımın kuyrukları $e^{-c t^2}$ gibi azalır. Bu bölüm, varyansını hesaplayamadığımız fonksiyonlar için böyle kuyruklar ispatlar.

## Soru

$\chi(G)$, bir $G$ çizgesinin kromatik sayısı olsun (D1, @def:chromatic-number) ve $G = G(n, p)$ olsun. Ne $\mathbb{E}[\chi(G)]$'yi ne de $\chi(G)$'nin varyansını veren bir formül vardır. Yine de P3, @ex:mart-chromatic şunu gösterdi:
$$ \mathbb{P}\big( |\chi(G) - \mathbb{E}[\chi(G)]| \ge \lambda \sqrt{n - 1} \big) \le 2 e^{-\lambda^2/2} \qquad \text{şu değerler için: } \lambda > 0 . $$
İspat, çizgeyi her adımda bir köşe olmak üzere açığa çıkarır. $k$ köşesinden sonra, ilk $k$ köşe arasındaki ayrıtlar verildiğinde $\chi(G)$'nin koşullu beklenen değerini alır. Bu beklenen değerler, adımlarının büyüklüğü en çok 1 olan bir martingal oluşturur ve Azuma-Hoeffding eşitsizliği (P3, @prop:mart-azuma) ispatı bitirir.

Sınır her $p$ için geçerlidir ve ispatı beklenen değerin bilinmesini gerektirmez. Ama $\chi$ küçük olduğunda $\lambda \sqrt{n}$ penceresi işe yaramaz. @fig:expo-opening içindeki resimde kromatik sayı 2 ya da 3'tür, $n = 400$ için pencere ise yaklaşık $20 \lambda$'dır.

## Örnekler ne gösteriyor?

@fig:expo-opening içindeki resimde derecenin beklenen değeri $(n - 1) p$'dir; bu, $n = 50$ için 1.4, $n = 400$ için 1.8'dir. Bir çizge için $\chi \le 2$ ancak ve ancak çizgenin uzunluğu tek sayı olan bir döngüsü yoksa sağlanır. Uzunluğu $k$ olan sabit bir döngü $p^k$ olasılıkla bulunur ve $[n]$ üzerinde uzunluğu $k$ olan $n (n - 1) \cdots (n - k + 1)/(2k)$ döngü vardır. Bu yüzden uzunluğu $k$ olan döngülerin beklenen sayısı $((n - 1) p)^k/(2k)$'ye yakındır ve $n$ büyüdükçe uzunluğu tek sayı olan döngüler yaygınlaşır.

Derecenin beklenen değeri $n^{0.1}$ sonsuza ıraksar, dolayısıyla çok daha büyük $n$ için kromatik sayı 3'ü aşar. Soru, onun yüksek olasılıkla kaç değer aldığıdır. @thm:expo-shamir-spencer yanıtı verir: $p = n^{-\alpha}$ ve her sabit $\alpha > 5/6$ için en çok dört.

## Bölümün planı

Yöntemin üç parçası vardır ve bölüm her birini bir araca dönüştürür.

1. Fonksiyonu bir martingalin son terimi olarak yazın. $\xi_1, \dots, \xi_N$ bağımsız değişkenlerinin bir $f$ fonksiyonu için $\mathbb{E}[f \mid \xi_1, \dots, \xi_k]$ koşullu beklenen değerleri P3, @prop:mart-examples önermesindeki Doob martingalini oluşturur. $G(n, p)$ için değişkenler ikililer ya da köşelerdir ve martingal bir açığa çıkarma martingalidir (@sec:expo-exposure).
2. Adımlarını sınırlayın. $\xi_k$'nin değişmesi $f$'yi en çok $c_k$ kadar değiştiriyorsa martingalin $k$ numaralı adımı, uzunluğu en çok $c_k$ olan bir aralıkta bulunur.
3. Kuyruğu sınırlayın. Hoeffding lemması (P1, @lem:lln-hoeffding-lemma) her adımın üstel momentini sınırlar ve bu sınırların çarpımı sınırlı farklar eşitsizliğini, yani @thm:expo-bounded-differences teoremini verir.

@sec:expo-chromatic ve @sec:expo-applications kısımları bu aracı kromatik sayı, bağımsızlık sayısı, boş kutular ve küpteki kümeler için kullanır. @sec:expo-talagrand kısmı Talagrand eşitsizliğini ispatlar; @sec:expo-lis kısmı onu, en uzun artan alt dizi için $n^{1/2}$ yerine $n^{1/4}$ penceresini elde etmek üzere kullanır. @sec:expo-limits kısmı yöntemin nerede durduğunu gösterir.

::: check chk:expo-opening
1. $n = 400$ ve $\lambda = 2$ için P3'ün sınırı $\mathbb{E}[\chi(G)]$ etrafında hangi aralığı, hangi olasılıkla verir?
2. $n = 400$ için $G(n, n^{-0.9})$'daki üçgenlerin beklenen sayısını bulun. @fig:expo-opening içindeki resimde $\chi = 3$ olan örneklerin çoğunu bir üçgen açıklar mı?
3. Bir köşenin ayrıtları değiştiğinde en çok 1 değişen bir fonksiyon neden adımlarının büyüklüğü en çok 1 olan bir martingal verir?
:::
