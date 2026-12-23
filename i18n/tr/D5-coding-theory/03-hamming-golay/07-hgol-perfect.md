---
title: "Başka mükemmel kod yoktur"
source: content/D5-coding-theory/03-hamming-golay/07-hgol-perfect.md
source_hash: "1b71bbda"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki ailemiz ve iki istisnamız var. Alfabenin büyüklüğü bir asal kuvveti olduğunda, daha fazlasını arama işi tamamlanmıştır.

::: theorem thm:hgol-perfect-classification (Mükemmel kodların parametreleri) {lean="none: the theorem of Tietavainen and van Lint is not in Mathlib; the proof is long"}
$q$ bir asal kuvveti ve $C$, $q$ harfli bir alfabe üzerinde, uzunluğu $n$ olan bir mükemmel kod olsun. $C$'nin aşikâr olmadığını varsayın: en az iki kelimesi vardır, bütün uzay değildir ve, denklik farkıyla, uzunluğu tek sayı olan bir ikili tekrar kodu değildir. O zaman uzunluğu, kelime sayısı ve en küçük uzaklığı $(n, M, d)$ şunlardan birininkidir:

1. bir Hamming kodu: $r \ge 2$ ile $n = (q^r - 1)/(q - 1)$, $M = q^{n-r}$ ve $d = 3$;
2. ikili Golay kodu: $q = 2$ ve $(23, 2^{12}, 7)$; ya da
3. üçlü Golay kodu: $q = 3$ ve $(11, 3^6, 5)$.
:::

Burada $C$ kodunun doğrusal olması gerekmez. Teoremi ispatlamıyoruz. A. Tietäväinen ispatı 1973'te tamamladı [@tietavainen1973]. Bölümün sonundaki notlar, üzerinde çalışan başkalarını da anar. @fig:hgol-perfect listeyi çizer.

::: figure fig:hgol-perfect {fig=d5-hgol-perfect width=1}
$q = 2, 3, 4, 5, 7, 8, 9$ harfli alfabeler üzerinde, $2 \le n \le 100$ olan ve en az iki kelimesi bulunan mükemmel kodların parametreleri; kodun uzayın tamamı olduğu durumlar gösterilmemiştir. Yatay ölçek logaritmiktir. Aşikâr tekrar kodları $d = n$ eğrisi üzerinde, Hamming kodları $d = 3$ doğrusu üzerindedir. Bunların dışındaki noktalar yalnızca iki Golay kodudur.
:::

## Sayımın açık bıraktığı

Doğrusal bir kod için @eq:hgol-perfect-count, $V_q(n, t)$'nin $q$'nun bir kuvveti olmasını gerektirir. Kısa bir program, aşikâr kodları atlamak için $n > 2t + 1$ koşuluyla, bu özelliği taşıyan $n < 5000$ ikili uzunluklarını arar. $t = 3$ için yalnızca $n = 23$'ü bulur. $t = 2$ için yalnızca $n = 90$'ı bulur; burada $V_2(90, 2) = 1 + 90 + 4005 = 2^{12}$'dir. Demek ki sayım bir $[90, 78, 5]$ koduna izin verir. Böyle bir kod yoktur. Golay iki olguyu da 1949'da gördü ve @exr:hgol-golay-note onun akıl yürütmesini izler.

Teoremin ana aracı, S. P. Lloyd'un 1957'de bulduğu ikinci bir koşuldur. $q$ harf üzerinde, yarıçapı $t$ ve uzunluğu $n$ olan bir mükemmel kod varsa, derecesi $t$ olan belirli bir polinomun 1 ile $n$ arasında $t$ farklı tam sayı sıfırı vardır. Polinom yalnızca $n$, $t$ ve $q$'ya bağlıdır. $t = 1$ için $1 + n(q - 1) - q x$'tir. Bir Hamming kodu için $1 + n(q - 1) = q^r$'dir, dolayısıyla sıfır $x = q^{r-1}$'dir; bu, simpleks kodunun ağırlığıdır. $\mathcal{G}_{23}$ için sıfırlar 8, 12 ve 16, $\mathcal{G}_{11}$ için 6 ve 9'dur. $n = 90$, $t = 2$ ve $q = 2$ için sıfırlar $x^2 - 91x + 2048$'inkilerdir. Bunun diskriminantı $91^2 - 4 \cdot 2048 = 89$'dur ve bu bir kare değildir. Demek ki bu sayılarla, doğrusal olsun olmasın, mükemmel bir kod yoktur. Bölüm 10 bu polinomları tanımlar.

## Teoremin söylemediği

- Parametreleri bir Hamming kodununkilerle aynı olan doğrusal bir kod bir Hamming kodudur. $d = 3$'tür, dolayısıyla denetim matrisinin sütunları farklı sınıflardadır (@thm:lcod-columns). Sütunların sayısı sınıfların sayısıdır, dolayısıyla her sınıftan bir sütun vardır.
- Doğrusal olmayan bir kodun parametreleri de aynı olabilir. $q = 2$ ve $n = 7$ için, sabit bir kelime eklemeye de izin verirsek, böyle her kod Hamming koduna denktir. $n = 15$ için başka birçok kod vardır. P. Östergård ve O. Pottonen, uzunluğu 15 olan ve birbirine denk olmayan 5983 mükemmel ikili kodu bir bilgisayarla saydı ve bunlardan yalnızca biri Hamming kodudur.
- Golay kodları benzersizdir. V. Pless, parametreleri bir Golay kodununkilerle aynı olan doğrusal bir kodun ona denk olduğunu 1968'de ispatladı [@pless1968]. P. Delsarte ve J.-M. Goethals 1975'te “doğrusal” sözcüğünü kaldırdı.
- Büyüklüğü bir asal kuvveti olmayan alfabeler için, örneğin $q = 6$ için, aşikâr olmayan hiçbir mükemmel kod bilinmiyor. $t = 1$ ve $t = 2$ için soru genel olarak açıktır.

## Ağırlığı 8 olan kelimeler

24 konumdan beşini alın. Ağırlığı 8 olan iki kelimenin ikisinde de bu beş konumda 1 olsaydı, toplamlarının ağırlığı en çok $3 + 3 = 6$ olurdu. En küçük uzaklık 8'dir, dolayısıyla bu olamaz. Demek ki beş konumluk her küme, ağırlığı 8 olan en çok bir kelimenin 1'lerinin içindedir. 759 kelime
$$ 759 \binom{8}{5} = 759 \cdot 56 = 42504 = \binom{24}{5} $$ {#eq:hgol-octads}
tane beşli kümeyi örter ve bunlar beşli kümelerin hepsidir. Demek ki kelime her zaman vardır ve yalnızca bir tanedir. @fig:hgol-lines içindeki yedi üçlü aynı şeyi nokta ikilileri için yapar: her ikili tek bir üçlünün içindedir. Bölüm 11 böyle küme sistemlerini inceler.

## Kullanımda

İki Voyager uzay aracı $\mathcal{G}_{24}$ kodunu 1979-1981 yıllarında Jüpiter'de ve Satürn'de kullandı. Kod, ikinci bir iç kodla birlikte, kameralar dışındaki aygıtların verilerini korudu. Golay kodu her veri biti için bir denetim biti ekler. Uranüs ve Neptün için onun yerini, yaklaşık her yedi veri biti için bir denetim biti ekleyen bir Reed-Solomon kodu aldı. Reed-Solomon kodları Bölüm 7'nin konusudur.

## Bu bölümün ele almadıkları

Golay kodlarını bir lider tablosuyla çözdük. Başka çözücüler kodun simetrisini kullanır. $\mathcal{G}_{24}$'ün otomorfizma grubu basit bir gruptur; Bölüm 6, $\mathcal{G}_{23}$'ü bir devirli kod olarak yeniden bulduğunda bu grubun adını verir. Ağırlık dağılımlarını, @thm:hgol-perfect-classification teoremini ve Golay kodlarının tekliğini ispatlamadık.

## Yedi noktalı düzlem {#sec:hgol-link-g2 link=G2}

$\mathbb{F}_2^3$'ün yedi vektörü ve @fig:hgol-lines içindeki yedi üçlü, [[fano-plane|Fano düzleminin]] noktaları ve doğrularıdır. G2'de bu, en küçük [[finite-projective-plane|sonlu projektif düzlemdir]]. $\operatorname{Ham}(3, q)$ kodunun denetim matrisinin sütunları $\mathbb{F}_q$ üzerindeki projektif düzlemin noktalarıdır ve simpleks kodunun bir kelimesinin sıfırları bir doğrunun noktalarıdır.

## Bir asal modülünde kareler {#sec:hgol-link-t1 link=T1}

11 ve 5 modülündeki karelerin kümeleri T1'in [[quadratic-residue|karesel kalanlarıdır]]. @prop:hgol-golay-self-dual önermesinin ispatı $-1$'in 11 modülünde bir kare olmamasını, $S$'nin simetrisi ise $-1$'in 5 modülünde bir kare olmasını kullanır. T1 genel kuralı ispatlar: tek sayı olan bir $p$ asalı için $-1$ sayısı, ancak ve ancak $p$'nin 4 ile bölümünden kalan 1 ise $p$ modülünde bir karedir.

::: check chk:hgol-perfect
1. Sırasıyla $q = 3, 2, 2, 3$ harf üzerindeki $(13, 3^{10}, 3)$, $(8, 2^4, 4)$, $(5, 2, 5)$ ve $(12, 3^6, 6)$ parametrelerinden hangileri mükemmel kodlara aittir?
2. $\operatorname{Ham}(r, 2)$ hangi $r$ için bir aşikâr mükemmel koddur?
3. $\mathcal{G}_{24}$'ün ağırlığı 8 olan kaç kelimesinde 1. konumda 1 vardır? Her konumun bunlardan aynı sayıda kelimede bulunduğunu kullanın.
:::
