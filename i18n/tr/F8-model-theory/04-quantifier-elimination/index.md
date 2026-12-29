---
title: Niceleyici eleme
source: content/F8-model-theory/04-quantifier-elimination/index.md
source_hash: "aa19ce66"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x^2 + bx + c = 0$ denkleminin hangi $b$ ve $c$ sayıları için bir çözümü vardır? Denklemi sağlayan $(b, c, x)$ noktaları, $b$ ve $c$ düzleminin üzerinde bir yüzey oluşturur. Düzlemin bir $(b, c)$ noktası, yüzeyin en az bir noktası onun üstünde ya da altındaysa cevaba aittir. Demek ki cevap yüzeyin gölgesidir ve @fig:qelm-opening onu gerçek sayılar üzerinde gösterir.

::: figure fig:qelm-opening {fig=f8-qelm-opening width=0.68}
Gerçek sayılar üzerinde $x^2 + bx + c = 0$ yüzeyi ve onun $b$ ve $c$ düzlemi üzerindeki gölgesi. Yüzeyin bir kıvrımı vardır ve gölge, kıvrımın altındaki $b^2 = 4c$ eğrisinde biter. Resim yüzeyin sınırlı bir parçasını gösterir ve $x$ eksenini göstermez.
:::

Gölge, $x$'ten söz etmeden betimlenebilir: $b^2 - 4c \geq 0$ kümesidir. $\exists x \, (x^2 + bx + c = 0)$ formülüyle başladık ve $b$ ile $c$ arasında bir eşitsizlikle bitirdik. Niceleyici gitti. Birinci formülü verilen $b$ ve $c$ için test etmek üzere bütün $x$ gerçek sayılarını taramamız gerekir. İkincisini test etmek için bir sayı hesaplarız.

Bu her formül için yapılabiliyorsa bir teoride *niceleyici eleme vardır*. F2 bunu yoğun sıralamalar için bir algoritmayla ispatladı. Bu bölüm, algoritma olmadan daha çok örnek bulan bir test verir ve sonuçları çıkarır. Hangi kümelerin tanımlanabilir, hangi gömmelerin elemanter ve hangi teorilerin tam olduğunu öğreniriz. Toplamayla tam sayılar için bir algoritmamız vardır ve sonunda onu çalıştırırız.

Kısım 4.1 üç cisim üzerindeki gölgeye bakar. Kısım 4.2 bir elemenin ne verdiğini toplar, Kısım 4.3'te test vardır. Kısım 4.4 daha azını ister: modeller arasındaki her gömmenin elemanter olmasını. Kısım 4.5 ve 4.6 kümeleri, vektör uzaylarını, sıralı grupları ve tam sayıları ele alır. Kısım 4.7 ve 4.8, olabilecek bütün denklemlerin çözümleri olduğu modelleri ve bu modellerin aksiyomlarını arar. Kısım 4.9, tam sayılar için ispatı bir programa çevirir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir varlıksal niceleyiciyi bir izdüşüm olarak okumak ve örneklerde bir kümenin gölgesini bulmak;
- iki modelini ortak bir alt yapı üzerinde karşılaştırarak bir teoride niceleyici eleme olduğunu ispatlamak;
- sonsuz bir kümede, bir vektör uzayında ve bir sıralı bölünebilir grupta tanımlanabilir kümeleri betimlemek;
- bir yapı bütün modellerine gömüldüğü için bir teorinin tam olduğunu ispatlamak;
- toplamayla tam sayılar hakkındaki cümlelere, küçük durumlarda elle ve bir programla karar vermek;
- bir teorinin varlıksal kapalı modellerini bulmak ve örneklerde bir teorinin model eşlikçisi olup olmadığına karar vermek.

## Ön koşullar

F2'den [[quantifier-elimination|niceleyici elemenin]] tanımını (@def:dfn-quantifier-elimination), tek niceleyiciye indirgemeyi (@lem:dfn-qe-one) ve yoğun sıralamalar örneğini (@thm:dfn-dlo-qe) bilmeniz gerekir. Kısım 4.6, F2'nin Presburger aritmetiği (@def:pa-presburger) hakkında açık bıraktığı bir soruyu cevaplar. Bölüm 1'den yeni sabitleri (@lem:mstr-new-constants), diyagramları (@prop:mstr-diagram), küçük elemanter alt yapıları (@thm:mstr-downward) ve elemanter zincirleri (@thm:mstr-elementary-chain) bilmeniz gerekir. Kısım 4.7 ve 4.8, Bölüm 2'deki evrensel ve tümevarımsal teorileri (@thm:cpct-universal-part, @thm:cpct-chang-los-suszko), Kısım 4.4 ise @thm:cpct-los-tarski teoremini kullanır.
