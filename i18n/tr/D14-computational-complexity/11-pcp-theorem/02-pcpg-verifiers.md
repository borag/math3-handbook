---
title: Üç biti okunan ispatlar
source: content/D14-computational-complexity/11-pcp-theorem/02-pcpg-verifiers.md
source_hash: "e3f0436c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Paralar ve yerler

::: definition def:pcpg-verifier (PCP doğrulayıcısı) {lean="none: Mathlib has no probabilistic machines"}
$r, q \colon \mathbb{N} \to \mathbb{N}$, değerleri en çok $n$'nin bir polinomu kadar olan fonksiyonlar olsun ve bir makine bunları $1^n$'den $n$'ye göre polinom zamanda hesaplasın. $r$ paralı ve $q$ sorulu bir **PCP doğrulayıcısı** (PCP verifier) $V$, $n = |x|$'e göre polinom zamanda çalışan deterministik bir makinedir. $x$ girdisini ve hilesiz paralardan oluşan bir $\rho \in \{0, 1\}^{r(n)}$ kelimesini alır. İspatı görmeden $q(n)$ *yerin* bir listesini yazar; bunlar ikili yazılmış pozitif tam sayılardır. Sonra $\pi \colon \{1, 2, 3, \dots\} \to \{0, 1\}$ *ispatının* bu yerlerdeki bitlerini alır ve kabul ya da reddeder.

$\mathrm{PCP}(r, q)$ sınıfı, şu iki özelliği sağlayan böyle bir doğrulayıcısı olan bütün $A$ kümelerinden oluşur.

1. *Tamlık.* $x \in A$ ise $V$'nin bütün paralar için kabul ettiği bir $\pi$ ispatı vardır.
2. *Sağlamlık.* $x \notin A$ ise $V$ her ispatı en az $\frac12$ olasılıkla reddeder.
:::

@fig:pcpg-verifier bir çalıştırmayı gösterir. İspatın sonsuz bir kelime olması yalnızca kolaylık içindir. Bir doğrulayıcı bir $x$ için en çok $q(n) \, 2^{r(n)}$ yere bakabilir ve öbür bitleri kimsenin yazması gerekmez. Doğrulayıcı aynı yeri iki kez sorabilir, dolayısıyla listesini her zaman tam olarak $q(n)$ yere tamamlayabilir.

::: figure fig:pcpg-verifier {fig=d14-pcpg-verifier width=0.95}
Üç sorulu bir doğrulayıcının bir çalıştırması. Girdi ve paralar üç yeri belirler. Cevap girdiye, paralara ve üç bite bağlıdır.
:::

$\mathrm{PCP}(c \lceil \log_2 (n + 2) \rceil, c)$ sınıflarının bütün $c \geq 1$ sabitleri üzerinden birleşimi için $\mathrm{PCP}(O(\log n), O(1))$, $\mathrm{PCP}(n^c + c, c)$ sınıflarının birleşimi için $\mathrm{PCP}(\mathrm{poly}(n), O(1))$ yazarız.

*Cevaplara bağlı yerler.* Doğrulayıcımız bütün yerleri okumadan önce belirler. Şimdi $q$ sorulu bir doğrulayıcı, her yeri önceki bitleri gördükten sonra seçsin. Sabit $x$ ve $\rho$ için soruları, en çok $2^q - 1$ yeri olan bir ikili ağaç oluşturur. Bizim türümüzden bir doğrulayıcı bunların hepsini sorabilir. Demek ki sabit bir $q$ için iki tür de aynı $\mathrm{PCP}(O(\log n), O(1))$ sınıfını verir ve bedel, soru sayısındaki $\frac{2^q - 1}{q}$ çarpanıdır.

*Daha küçük bir hata.* $V$'yi yeni paralarla $k$ kez çalıştırın ve bütün çalıştırmalar kabul ederse kabul edin. Bu, $k \, r(n)$ paraya ve $k \, q(n)$ soruya mal olur. Yanlış bir iddia en çok $2^{-k}$ olasılıkla geçer, çünkü ispat bütün çalıştırmalarda aynı kelimedir ve çalıştırmalar bağımsızdır. Aynı biçimde, $V$ yanlış iddiaları yalnızca en az $\eta > 0$ olasılıkla reddediyorsa $\lceil 1/\eta \rceil$ çalıştırma hatayı $\frac12$'nin altına indirir, çünkü $(1 - \eta)^{1/\eta} \leq e^{-1} < \frac12$.

::: proposition prop:pcpg-in-np (Böyle ispatlar sertifikadır) {lean="none: Mathlib has no probabilistic machines"}
$\mathrm{PCP}(O(\log n), O(1)) \subseteq \mathrm{NP}$.
:::

::: proof
$V$'nin $r(n) = c \lceil \log_2(n + 2) \rceil$ parası ve $c$ sorusu olsun. $2^{r(n)} \leq (2n + 4)^c$ rastgele seçim kelimesi vardır. $x$ için bir sertifika, bir yer ve bir bitten oluşan ikililerin bir listesidir; $V$'nin sorabileceği her yer listede tam olarak bir kez bulunur. Listenin, uzunluğu polinom olan en çok $c \, (2n + 4)^c$ ikilisi vardır. Polinom zamanlı bir makine $V$'yi bütün rastgele seçim kelimeleriyle çalıştırır, bitleri listeden alır ve $V$'nin her seferinde kabul ettiğini kontrol eder. $x \in A$ ise tamlık gereğince böyle bir liste vardır. $x \notin A$ ise her liste, rastgele seçim kelimelerinin en az yarısı için $V$'nin reddetmesine yol açar.
:::

Öbür kapsamaya **PCP teoremi** (PCP theorem) denir: $\mathrm{NP} \subseteq \mathrm{PCP}(O(\log n), O(1))$. Onu @sec:pcpg-proof kısmında @thm:pcpg-main olarak ispatlıyoruz.

## Bir aralık

Her rastgele seçim kelimesi için ne yaptığını yazarsak doğrulayıcı, formüller hakkında bir önermeye dönüşür.

::: definition def:pcpg-csp (Kısıt sağlama, aralık problemi) {lean="none: only used for a problem on words"}
$q \geq 1$ olsun. Her kısıtında $q$ bit olan bir **kısıt sağlama problemi**nin (constraint satisfaction problem) bir $I$ örneğinin, değerleri $\{0, 1\}$ içinde olan $v \geq 1$ değişkeni ve $m \geq 1$ *kısıttan* oluşan bir listesi vardır. Bir kısıt, yinelenebilen $q$ değişkenin bir listesi ile $\{0, 1\}^q$ içindeki kabul edilen kelimelerin, $2^q$ bitlik bir tablo olarak yazılmış bir kümesidir. $\mathrm{val}(I)$ sayısı, bir atamanın sağladığı kısıtların en büyük oranıdır.

Bir [[promise-problem|vaat problemi]], ayrık kelime kümelerinden oluşan bir $(Y, N)$ ikilisidir. Her $A \in \mathrm{NP}$ için, $x \in A$ iken $f(x) \in Y$ ve $x \notin A$ iken $f(x) \in N$ olan, polinom zamanda hesaplanan bir $f$ fonksiyonu varsa bu problem $\mathrm{NP}$-zordur. $0 < \varepsilon < 1$ için, $q$ bitli ve $\varepsilon$ aralıklı **aralık problemi** (gap problem), şu kümelerle verilen vaat problemidir:
$$ Y = \{ I : \mathrm{val}(I) = 1 \} , \qquad N = \{ I : \mathrm{val}(I) \leq 1 - \varepsilon \} . $$ {#eq:pcpg-gap}
:::

$Y$ ile $N$ arasındaki örnekler için hiçbir şey istenmez. $Y$ ve $N$ üzerinde polinom zamanda doğru karar veren bir makine, bu aradaki örnekler üzerinde istediğini yapabilir. Aralık problemi $\mathrm{NP}$-zorsa ve böyle bir makine varsa $\mathrm{P} = \mathrm{NP}$ olur. @fig:pcpg-gap içindeki resimde indirgeme, elemanları doğrunun bir ucuna gönderir ve onlarla öbürleri arasında boş bir kısım bırakır.

::: figure fig:pcpg-gap {fig=d14-pcpg-gap width=0.95}
Bir aralık problemine indirgeme. $A$ dışındaki kelimeler en çok $1 - \varepsilon$ olan değerlere gider ve hiçbir kelime boş kısma düşmez.
:::

::: theorem thm:pcpg-equivalence (PCP teoreminin iki biçimi) {lean="none: Mathlib has no probabilistic machines"}
Aşağıdakiler denktir.

1. $\mathrm{NP} \subseteq \mathrm{PCP}(O(\log n), O(1))$.
2. Öyle $q \geq 1$ ve $0 < \varepsilon < 1$ vardır ki $q$ bitli ve $\varepsilon$ aralıklı aralık problemi $\mathrm{NP}$-zordur.
:::

::: proof
*Bir doğrulayıcıdan bir aralığa.* $\mathrm{NP}$-tam bir $L$ kümesi, örneğin $3$-SAT alın. Birinci önerme gereğince onun $c \lceil \log_2(n + 2) \rceil$ paralı ve $c$ sorulu bir doğrulayıcısı vardır. $q = c$ koyun. $x$ girdisi için bir makine bir $I_x$ örneği yazar. Sayısı polinom olan $\rho$ rastgele seçim kelimelerinin hepsinden geçer. Her biri için $q$ yerin listesini hesaplar ve doğrulayıcıyı $2^q$ olası cevabın her biriyle çalıştırır. Böylece bir kısıt bulur. Değişkenler, ortaya çıkan yerlerdir; yeniden numaralanırlar.

Bir atama, okunabildiği kadarıyla, bir ispattır. Sağlanan kısıtların oranı, doğrulayıcının onu kabul etme olasılığıdır. Demek ki $x \in L$ için $\mathrm{val}(I_x) = 1$, $x \notin L$ için $\mathrm{val}(I_x) \leq \frac12$ olur. Başka bir $A \in \mathrm{NP}$ kümesi için önce $A$'yı $L$'ye indirgeyin. Buna göre $q$ bitli ve $\frac12$ aralıklı aralık problemi $\mathrm{NP}$-zordur. $q$ sayısı bütün $\mathrm{NP}$ için aynı sayıdır, çünkü yalnızca bir doğrulayıcı kullandık.

*Bir aralıktan bir doğrulayıcıya.* $A \in \mathrm{NP}$ ve $f$, $A$'nın aralık problemine indirgemesi olsun. $f(x)$ örneğinin $m$ kısıtı vardır ve yalnızca $f$'nin çalışma süresine bağlı olan, $p(n) \geq 1$ koşullu bir $p$ polinomu için $m \leq p(n)$ olur. $\ell(n)$, $2^{\ell(n)} \geq p(n)$ olan en küçük sayı olsun. İspat, $f(x)$ için bir atamadır. Doğrulayıcının bir çalıştırması $\ell(n)$ para alır, bunları $0$'dan $2^{\ell(n)} - 1$'e kadar bir $\rho$ sayısı olarak okur ve $0$'dan sayılmak üzere $\rho \bmod m$ numaralı kısıtı kontrol eder.

$x \in A$ ise en iyi atama bütün paralar için kabul edilir. $x \notin A$ olsun. Her kısıta rastgele seçim kelimelerinin en az $\lfloor 2^{\ell} / m \rfloor$ tanesi düşer ve $2^\ell / m \geq 1$ olduğundan bu sayı en az $\frac{2^\ell}{2m}$'dir. En az $\varepsilon m$ kısıt ihlal edilir, dolayısıyla bir çalıştırma en az $\frac{\varepsilon}{2}$ olasılıkla reddeder. Yinelenen çalıştırmalar hakkındaki nota göre $\lceil 2 / \varepsilon \rceil$ çalıştırmanın hatası $\frac12$'nin altındadır. Bu, sabit sayıda çalıştırmadır. Demek ki doğrulayıcının $O(\log n)$ parası, tam olarak $\lceil 2 / \varepsilon \rceil \, \ell(n)$ parası, ve $\lceil 2 / \varepsilon \rceil \, q$ sorusu vardır.
:::

Tanımımızın kesin biçimine uymak için doğrulayıcı, büyük bir $c$ ile $c \lceil \log_2(n + 2) \rceil$ para alır ve gerek duymadığı paraları göz ardı eder.

Birinci biçim okumayla, ikincisi bir yaklaşımın zorluğuyla ilgilidir. Aralık büyütme ikinci biçimle çalışır ve @sec:pcpg-proof onun sonucunu bir doğrulayıcıya geri çevirir. Yalnızca @sec:pcpg-exponential doğrudan bir doğrulayıcıdan söz eder.

::: pitfall pit:pcpg-first-proof (İspat, paralar atılmadan önce yazılır)
$\pi$'yi yazan kişi doğrulayıcıyı ve girdiyi bilir, ama paraları bilmez. Bölüm 10'da bir ispatlayıcı bir soruyu gördükten sonra cevap veriyordu ve aynı soruya iki farklı biçimde cevap verebiliyordu. Yazılı bir ispat bunu yapamaz. Bir yerin birçok farklı çalıştırmada okunabilmesinin ve her zaman aynı biti tutmasının nedeni budur.
:::

::: check chk:pcpg-verifiers
1. Bir doğrulayıcının $10$ parası ve $3$ sorusu var. Bir girdi için ispatın kaç yeri önemli olabilir?
2. $3$ sorulu bir doğrulayıcı her yeri önceki bitleri gördükten sonra seçiyor. Hepsini bir kerede belirlemek zorundaysa kaç yere ihtiyacı olur?
3. $x \in A$ olsun. @thm:pcpg-equivalence ispatında $\mathrm{val}(I_x)$'in değeri nedir ve tamlığın $1$ olması nerede kullanıldı?
:::
