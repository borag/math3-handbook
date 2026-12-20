---
title: Çizgeler
source: content/D1-discrete-mathematics/09-graphs/index.md
source_hash: "6e84c02e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Königsberg şehrinde bir nehir bir adanın çevresinden akar ve iki kola ayrılır. @fig:konigsberg içindeki gibi, yedi köprü dört kara parçasını birbirine bağlar. Şehrin insanları bir soru sordu: şehirde yürüyüp her köprüden tam olarak bir kez geçebilir misiniz? Euler bu soruyu 1736'da yanıtladı. Karanın biçiminin, köprülerin uzunluğunun ve sokakların sırasının önemli olmadığını gördü. Yalnızca tek bir şey önemlidir: hangi köprü hangi iki kara parçasını birbirine bağlar. Bu yüzden her kara parçasının yerine bir nokta, her köprünün yerine de iki nokta arasında bir çizgi koydu.

::: figure fig:konigsberg {fig=d1-konigsberg width=0.95}
Königsberg'in yedi köprüsü. Solda: nehir, $A$ adası, $B$ ve $C$ kıyıları ve iki kol arasındaki $D$ karası. Sağda: her kara parçası için bir köşe ve her köprü için bir ayrıt. $A$ köşesinin 5 ayrıtı vardır, $B$, $C$ ve $D$ köşelerinin ise 3'er ayrıtı vardır.
:::

Sağdaki resim bir çizgedir: köşe denen noktalardan oluşan bir küme ile ayrıt denen çizgilerden oluşan bir küme. Her ayrıt iki köşe arasındadır. Euler bu resimle cevabı hemen gördü. Her köprüden bir kez geçen bir yürüyüş, başlangıç ve bitiş dışında, bir kara parçasına girdiği kadar o parçadan çıkar. Bu yüzden en çok iki kara parçası dışında hepsi çift sayıda köprüye değmelidir. Königsberg'de dördü de tek sayıda köprüye değer ve böyle bir yürüyüş yoktur.

Bu bölüm, cildin çizgeleri anlatan kesimini başlatır. Bölüm 10 ile 14'ün kullandığı tanımları verir: basit çizgeler, dereceler, adları olan özel çizgeler, alt çizgeler, tümleyenler ve izomorfizma. İlk teorem, Bölüm 1'deki el sıkışma lemmasının çizge diliyle söylenişidir. Bu teorem, hangi sayı listelerinin bir çizgenin dereceleri olduğu sorusuna ve bu soruyu yanıtlayan bir algoritmaya götürür. Bölüm, bir çizgeyi bilgisayarda saklamanın iki yoluyla ve Bölüm 9 ile 14 arasındaki programların ortak kullandığı, çizgeler için Go tipiyle biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir problemi bir çizgeyle modellemek ve köşelerin ve ayrıtların neyi temsil ettiğini söylemek;
- çizge sözcüklerini kullanmak: köşe, ayrıt, komşu, derece, düzenli;
- derecelerin toplamının ayrıt sayısının iki katı olduğunu ispatlamak ve bunu, verilen derecelere sahip bir çizgenin var olmadığını göstermek için kullanmak;
- bir sayı listesinin bir çizgenin derece dizisi olup olmadığına Havel-Hakimi algoritmasıyla karar vermek ve böyle bir çizge kurmak;
- tam çizgeleri, yolları, döngüleri, tam iki parçalı çizgeleri, hiperküpleri ve Petersen çizgesini adlandırmak, çizmek ve ayrıtlarını saymak;
- bir alt çizgeyi üretilmiş bir alt çizgeden ayırt etmek ve bir çizgenin tümleyenini bulmak;
- iki çizgenin izomorf olduğunu bire bir örten bir fonksiyonla, olmadığını ise bir değişmezle ispatlamak;
- bir çizgeyi komşuluk listeleri ya da 0 ve 1'lerden oluşan bir matris olarak saklamak ve bir programla bir metin dosyasından çizge okumak.

## Ön koşullar

Bölüm 1'e ihtiyacınız var: el sıkışma sayımı (@prop:handshake-count) ve [[double-counting|iki yoldan sayma]]. Bölüm 2'den, $n$ elemanlı bir kümenin 2 elemanlı alt kümelerinin sayısı olarak $\binom{n}{2}$ binom katsayısına ihtiyacınız var. F1'den [[relation|bağıntılar]] ve [[symmetric-relation|simetrik bağıntılar]] (F1 Bölüm 6), [[bijective|bire bir örten]] fonksiyonlar (F1 Bölüm 5), [[equivalence-relation|denklik bağıntıları]] (F1 Bölüm 6) ve [[pigeonhole-principle|güvercin yuvası ilkesi]] (F1 Bölüm 10) gerekir. Son kısımda matris çarpımları üzerine A1'e bir bağlantı vardır; onu atlayabilirsiniz.
