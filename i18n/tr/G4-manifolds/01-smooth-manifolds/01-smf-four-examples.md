---
title: Başlangıç için dört uzay
source: content/G4-manifolds/01-smooth-manifolds/01-smf-four-examples.md
source_hash: "e687ceca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tanımlardan önce, @fig:smf-opening içindeki dört test uzayına tek tek bakıyoruz. Her biri için iki soru soruyoruz. Uzay nerede yaşıyor? Ve uzayın bir noktasına nasıl koordinatlar veririz?

## Küre

Birim küre şudur:
$$ S^2 = \{ (x, y, z) \in \mathbb{R}^3 : x^2 + y^2 + z^2 = 1 \} . $$
Küre $\mathbb{R}^3$ içinde yaşar ve topolojisini $\mathbb{R}^3$'ün bir alt uzayı olarak alır. Kuzey kutbunun $(0, 0, 1)$ yakınında küre, açık birim daire üzerinde $z = \sqrt{1 - x^2 - y^2}$ fonksiyonunun grafiğidir. Bu yüzden $(x, y, z) \mapsto (x, y)$ dönüşümü orada koordinat verir. Bu dönüşüm ekvatorda bozulur, çünkü orada kürenin iki noktası dairenin bir noktasının üzerinde durur. Bu türden altı dönüşüm, yani $x > 0$, $x < 0$, $y > 0$, $y < 0$, $z > 0$ ve $z < 0$ yarı uzaylarının her biri için bir tane, küreyi örter. Başka bir yol iki dönüşüm kullanır: kuzey ve güney kutbundan yapılan stereografik izdüşümler (@sec:smf-atlases).

Hiçbir dönüşüm tek başına bütün küre üzerinde koordinat veremez. Böyle bir dönüşüm, $S^2$'den $\mathbb{R}^2$'nin bir açık kümesi üzerine bir homeomorfizma olurdu. Ama $S^2$ kompakttır ve $\mathbb{R}^2$'nin boş olmayan bir açık kümesi kompakt değildir. Böyle bir küme ya bütün $\mathbb{R}^2$'dir ve sınırlı değildir, ya da kapalı değildir, çünkü $\mathbb{R}^2$ bağlantılıdır. Bu yüzden küre üzerinde her zaman en az iki koordinat dönüşümüne ihtiyacımız vardır ve bunların örtüştükleri yerde nasıl uyuştuğunu sormamız gerekir.

## Simit

Yarıçapları $a > b > 0$ olan dönel simit, şu dönüşümün görüntüsüdür:
$$ \mathbf{x}(u, v) = \big( (a + b\cos v)\cos u, \ (a + b\cos v)\sin u, \ b\sin v \big) . $$ {#eq:smf-torus}
$u$ açısı dönme ekseninin etrafında, $v$ açısı ise tüpün etrafında döner. Simidin bir noktasının birçok açı ikilisi vardır: $(u, v)$, $(u + 2\pi, v)$, $(u, v + 2\pi)$ ve benzerleri. Tek bir ikili elde etmek için her açıya $2\pi$ uzunluğunda bir aralık seçeriz. $u \in (0, 2\pi)$ ve $v \in (0, 2\pi)$ alırsak $u = 0$ çemberini ve $v = 0$ çemberini kaybederiz. Açık aralıkların dört seçimi, yani her açı için $(0, 2\pi)$ ya da $(-\pi, \pi)$, simidi birlikte örten dört koordinat dönüşümü verir (@fig:smf-torus-charts).

Simidin ikinci bir betimlemesi vardır: iki çemberin $S^1 \times S^1$ çarpımı. $S^1 \times S^1$'in bir noktası, birim karmaşık sayıların $(e^{iu}, e^{iv})$ ikilisidir ve $(e^{iu}, e^{iv}) \mapsto \mathbf{x}(u, v)$ dönüşümü dönel simit üzerine bir homeomorfizmadır. Bu ikinci betimleme $\mathbb{R}^3$'ü hiç kullanmaz. $\mathbb{C}^2 = \mathbb{R}^4$ içinde yaşar ve $a$ ile $b$ sayılarının hiçbir rolü yoktur.

## Projektif düzlem

Gerçek projektif düzlem $\mathbb{R}P^2$, $\mathbb{R}^3$ içinde $0$'dan geçen doğruların kümesidir. G1 onu bir [[orbit-space|yörünge uzayı]] olarak topolojik uzay yaptı: her doğru birim küreyle $\pm p$ biçiminde iki karşıt noktada kesişir ve $\mathbb{R}P^2 = S^2/\{\pm 1\}$ olur (@def:spq-orbit-space). $\mathbb{R}P^2$'nin bir noktası $\mathbb{R}^3$'ün bir noktası değildir. Bir doğrudur, ya da bir nokta çiftidir.

Koordinatlar, doğruların kestiği bir düzlemden gelir. $0$'dan geçen ve $z = 0$ düzleminde olmayan bir doğru, $z = 1$ düzlemiyle tek bir $(s, t, 1)$ noktasında kesişir ve $(s, t)$ o doğrunun koordinatlarıdır. $z \ne 0$ olmak üzere $(x, y, z)$'den geçen doğru $(x/z, y/z)$ koordinatlarını alır. $z = 0$ düzlemindeki doğruların bu dönüşümde koordinatı yoktur. Onlar $x = 1$ düzleminden ya da $y = 1$ düzleminden koordinat alır (@fig:smf-projective). Her doğru bu üç düzlemden en az biriyle kesişir, bu yüzden üç dönüşüm $\mathbb{R}P^2$'yi örter.

@fig:smf-opening (c) içindeki daire, aşağıdan bakılan $z \le 0$ alt yarım küresidir. $0$'dan geçen her doğru kapalı alt yarım küreyle kesişir: doğru yatay değilse bir noktada, yatay ise ekvatorun iki karşıt noktasında. Demek ki $\mathbb{R}P^2$, karşıt sınır noktaları yapıştırılmış kapalı dairedir.

## Dönme grubu

$\mathbb{R}^3$'ün bir dönmesi, $A^{\mathsf T} A = I$ ve $\det A = 1$ koşullarını sağlayan $3 \times 3$ bir $A$ matrisidir. Bu matrisler $SO(3)$ grubunu oluşturur ve bütün $3 \times 3$ matrislerin $\mathbb{R}^9$ uzayında yer alır. Bir dönmenin dokuz elemanı serbest değildir: $A^{\mathsf T} A$ matrisi simetrik olduğu için $A^{\mathsf T} A = I$ denklemi onlara altı koşul getirir. Bu yüzden $9 - 6 = 3$ serbest sayı bekleriz ve $SO(3)$'ün her noktasının yakınında $\mathbb{R}^3$'ün bir parçası gibi görünmesi gerekir.

Üç iyi sayı geometriden gelir. $I$'dan farklı her dönme, uzayı bir eksen etrafında, yani bir $\mathbf{n}$ birim vektörü etrafında, $t \in (0, \pi]$ açısı kadar çevirir. O zaman $t\mathbf{n}$ vektörü $\pi$ yarıçaplı kapalı yuvarın içinde yer alır ve $I$ dönmesi $\mathbf{0}$'a gider. $\mathbf{n}$ etrafında $\pi$ kadar dönme, $-\mathbf{n}$ etrafında $\pi$ kadar dönmeye eşittir. Böylece $SO(3)$, @fig:smf-opening (d) içindeki gibi, karşıt sınır noktaları yapıştırılmış $\pi$ yarıçaplı kapalı yuvardır. @sec:smf-rotations bunu ispatlar.

## Dördünün ortak yanı

Her durumda uzayı örten koordinat dönüşümleri bulduk ve her dönüşüm, uzayın bir parçasından $\mathbb{R}^2$ ya da $\mathbb{R}^3$'ün bir açık kümesi üzerine bire bir bir dönüşümdür. İki dönüşümün örtüştüğü yerde bir noktanın iki koordinat kümesi vardır ve bir kümeden ötekine geçiş, $\mathbb{R}^n$'nin açık kümeleri arasında bir dönüşümdür. Küre ve simit üzerinde bu geçişler pürüzsüzdür; bu, N2 ile kontrol edilebilir. $\mathbb{R}P^2$ üzerinde $(x/z, y/z)$'den $(y/x, z/x)$'e geçiş $s \ne 0$ üzerinde $(s, t) \mapsto (t/s, 1/s)$ dönüşümüdür ve o da pürüzsüzdür.

Bu bölümün fikri, bu pürüzsüz koordinat değişimlerini tanım yapmaktır. Pürüzsüz manifold, koordinat değişimleri pürüzsüz olan bir koordinat dönüşümleri ailesiyle donatılmış bir uzaydır. Herhangi bir $\mathbb{R}^N$ içinde yer alması gerekmez. Bu, $\mathbb{R}P^2$ ve $SO(3)$ için, daha sonra da fizikten ve grup teorisinden gelen uzaylar için önemlidir. G3, $\mathbb{R}^3$ içindeki yüzeylerle çalıştı; orada yüzeyin çevresindeki uzay işin büyük kısmını yapıyordu. Bundan sonra bütün işi haritalar yapar.

::: check chk:smf-four-examples
1. $(2, -4, 2)$'den geçen doğrunun $(x/z, y/z)$ koordinatlarını ve $(y/x, z/x)$ koordinatlarını bulun.
2. @eq:smf-torus simidinin hangi noktalarını $u \in (-\pi, \pi)$ ve $v \in (0, 2\pi)$ olan dönüşüm kaçırır?
3. Simitten $\mathbb{R}^2$'nin bir açık kümesi üzerine hiçbir dönüşüm neden bir homeomorfizma olamaz?
:::
