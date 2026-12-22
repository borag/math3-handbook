---
title: "Boyut"
source: content/G7-algebraic-varieties/04-dimension-of-varieties/index.md
source_hash: "2e6c0c32"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğrusal cebirde her yeni denklem bir boyut eksiltir ya da hiç eksiltmez. Uzayda iki doğrusal denklem genellikle bir doğru bırakır. Daha yüksek dereceli polinomlar için de aynısını bekleriz. Ama $xz = 0$ ve $yz = 0$ denklemlerine bakın. Bunlar bağımsızdır, yine de koca bir düzlem ikisini de sağlar (@fig:vdim-opening). Demek ki denklemleri saymak yetmez. Bir çözüm kümesinin boyutu nedir ve beklediğimiz sayıdan ne kadar uzak olabilir?

::: figure fig:vdim-opening {fig=g7-vdim-opening width=0.62}
Uzayda $xz$ ile $yz$'nin ortak sıfırları: $z = 0$ düzlemi ve $x = y = 0$ doğrusu. İki denklem, boyutu $2$ olan bir parça ile boyutu $1$ olan bir parça bırakmıştır.
:::

Bu bölüm her varyeteye bir boyut verir. Tanım koordinat kullanmaz: indirgenemez kapalı kümelerden kaç tanesinin kesin kapsamayla iç içe konabileceğini sayar. Onu hesaplanabilir yapan teorem, bu sayının bir aşkınlık derecesi, yani varyete üzerindeki bağımsız fonksiyonların sayısı olduğunu söyler. Demek ki boyutu fonksiyon cisminden bulabiliriz.

Bunu iki yol daha izler. Biri denklemlerden geçer. İndirgenemez bir varyetenin tamamında sağlanmayan tek bir denklem alın. O zaman sıfır kümesinin her bileşeninin boyutu bir eksiktir ya da hiç sıfır yoktur. $m$ denklemle her bileşen en çok $m$ kaybeder. Öbürü dönüşümlerden geçer. Bir varyete bir dönüşümle bir başkasının üzerine yayılıyorsa boyutu, tabanın boyutu ile genel bir lifin boyutunun toplamıdır. Bu teoremle, bir matris kümesinin boyutunu tek bir denklem çözmeden hesaplayabiliriz. Teorem Bölüm 10'da her kübik yüzeyin bir doğru içerdiğini gösterecektir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir varyetenin boyutunu zincirlerden, fonksiyon cisminden, denklemlerinden ve bir dönüşümden bulmak;
- bir morfizmanın sonlu olup olmadığına karar vermek ve bir projektif varyeteyi sonlu bir dönüşümle bir projektif uzayın üzerine izdüşürmek;
- bir kesişimin boyutunu kestirmek ve iki projektif varyetenin kesişmek zorunda olduğunu göstermek;
- liflerin boyutu teoremini kullanmak ve onunla bir varyetenin indirgenemez olduğunu ispatlamak;
- rankı en çok $r$ olan matrislerin varyetesinin boyutunu bulmak;
- bir varyetenin yerine, fonksiyon cismi aynı olan bir hiperyüzey koymak;
- burulmuş kübiğin iki yüzeyle elde edildiğini, idealinin ise üç üreteç gerektirdiğini göstermek;
- bir boyutu sonlu cisimler üzerindeki nokta sayısından tahmin etmek ve tahmini hangi teoremin desteklediğini söylemek.

## Ön koşullar

Bu kitaptan ilk üç bölüm gerekir.

- Bölüm 1: indirgenemez varyeteler ve bileşenler, koordinat halkaları, çarpımlar.
- Bölüm 2: projektif varyeteler, afin koni, projektif Nullstellensatz, burulmuş kübik.
- Bölüm 3: morfizmalar, bir projektif varyetenin kapalı görüntüsü, fonksiyon cismi.

A5'ten [[transcendence-degree|aşkınlık derecesi]] (Bölüm 11) ve [[primitive-element-theorem|ilkel eleman teoremi]] ile birlikte [[separable-extension|ayrılabilir genişlemeler]] (Bölüm 4) gerekir. A7'den [[krull-dimension|Krull boyutu]] (Bölüm 1), [[integral-element|tam elemanlar]] ve [[finite-algebra|sonlu cebirler]] (Bölüm 5), [[noether-normalization|Noether normalleştirmesi]] (Bölüm 6) ve [[krull-principal-ideal-theorem|Krull esas ideal teoremi]] (Bölüm 7) gerekir.
