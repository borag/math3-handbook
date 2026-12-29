---
title: Friedman'ın hilesi
source: content/F13-proof-theory/07-dialectica/04-dial-friedman.md
source_hash: "238c1661"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathsf{PA}$'nın $\exists y \, P(y)$'yi ispatladığını varsayalım. @thm:dial-negative gereğince $\mathsf{HA}$, $\neg \neg \exists y \, P(y)$'yi ispatlar. İki değillemeden kurtulmak için, sezgici mantıkta bulunmayan bir kurala ihtiyacımız olurdu. 1978'de H. Friedman, tek satırlık bir düşünce gerektiren bir çıkış yolu buldu. Yanlış, sezgici bir ispatta özel bir rol oynamaz. Demek ki yerine başka herhangi bir formül koyabiliriz. O zaman neden iddianın kendisini koymayalım?

## Yanlışın yerinde bir formül

::: definition def:dial-friedman-translation (Friedman çevirisi) {lean="none: Mathlib has no intuitionistic arithmetic"}
$C$, $\mathsf{HA}$'nın bir formülü olsun. Her $A$ formülü için bağlı değişkenlerin adlarını, $C$'nin hiçbir değişkeni $A$'da bağlı olmayacak biçimde seçin. $A$'da her $t = u$ eşitliğinin yerine $(t = u) \vee C$ ve her $\bot$'nin yerine $C$ koyunca elde edilen $A^C$ formülüne $A$'nın **Friedman çevirisi** (Friedman translation) denir.
:::

Demek ki $(A \wedge B)^C$, $A^C \wedge B^C$'dir ve aynısı öbür bağlaçlar ve niceleyiciler için de geçerlidir. Ama $(\neg A)^C$, $A^C \rightarrow C$'dir. Değişkenlerle ilgili koşul gereklidir. $C$, $\exists y \, P(x, y)$ ise $x$, $C$'de serbesttir. Bir $\forall x \, (x = x)$ formülü $\forall z \, (z = z \vee C)$ olmalıdır, $\forall x \, (x = x \vee C)$ değil; ikincisinde niceleyici $C$'nin $x$'ini yakalardı.

::: lemma lem:dial-friedman (İspatlar çeviriden sağ çıkar) {lean="none: Mathlib has no intuitionistic arithmetic"}

1. Her $A$ formülü için $C \vdash_{\mathsf{HA}} A^C$.
2. $\Gamma \vdash_{\mathsf{HA}} A$ ise $\Gamma^C \vdash_{\mathsf{HA}} A^C$.
3. $P$ niceleyicisizse $\mathsf{HA} \vdash P^C \leftrightarrow (P \vee C)$.
:::

::: proof
*Madde 1.* $A$ üzerinde tümevarım. Eşitlikler için $\vee$'nin girişini kullanın; $\bot$ için yapılacak bir şey yoktur. $A^C$ ve $B^C$'den $(A \wedge B)^C$'yi elde ederiz. Birinden $(A \vee B)^C$'yi elde ederiz. $B^C$'den $(A \rightarrow B)^C$'yi elde ederiz. Niceleyiciler için, $x$ $C$'de serbest olmamak üzere, $A(x)$ için hipotezi kullanın.

*Madde 2.* Türetim üzerinde tümevarım. $\forall$I, $\exists$E ve tümevarım kurallarının uygulamalarına ait değişkenleri, $C$'de geçmeyecek biçimde yeniden adlandırabiliriz. O zaman $\wedge$, $\vee$, $\rightarrow$, $\forall$ ve $\exists$ kuralları ve tümevarım kuralı aynı kurallara gider. $\bot$ kuralı için elimizde $C$ vardır ve $A^C$ gerekir; bu, madde 1'dir. $s = s$ aksiyomu ve tanımlayıcı eşitlikler $(s = s) \vee C$'ye ve benzerlerine gider; bunlar $\vee$'nin girişiyle çıkar. Eşitliğin öbür kuralı için elimizde $(s = s') \vee C$ ve $A^C(s)$ vardır. Birinci durumda $A^C(s')$ aynı kuralla, ikinci durumda madde 1 ile çıkar. $S(s) = 0 \rightarrow \bot$ aksiyomu $(S(s) = 0) \vee C \rightarrow C$'ye gider. Bu türetilebilir, çünkü birinci durum olanaksızdır. Son aksiyom benzerdir.

*Madde 3.* $P$ üzerinde tümevarım. Eşitlikler ve $\bot$ için sağlanır, çünkü $\bot \vee C$, $C$'ye denktir. İddia $P$ ve $Q$ için sağlanıyorsa şunları karşılaştırmalıyız:
$$ \begin{aligned} (P \vee C) \wedge (Q \vee C) \ &\text{ ile } \ (P \wedge Q) \vee C , \\ (P \vee C) \vee (Q \vee C) \ &\text{ ile } \ (P \vee Q) \vee C , \\ (P \vee C) \rightarrow (Q \vee C) \ &\text{ ile } \ (P \rightarrow Q) \vee C . \end{aligned} $$
İlk iki ikilinin denkliği durumlara ayırarak görülür. Üçüncü ikilide sağ taraf sol tarafı durumlara ayırarak gerektirir. Öbür yön için @lem:dial-decidable lemmasındaki $P \vee \neg P$'yi kullanın. $P$ ise sol taraf $Q \vee C$'yi, dolayısıyla $(P \rightarrow Q) \vee C$'yi verir. $\neg P$ ise $P \rightarrow Q$.
:::

Yalnızca son adım $P$'nin karar verilebilir olmasını gerektirir. Yöntemin sınırlarının nedeni de budur.

## Markov kuralı

::: theorem thm:dial-markov-rule (Markov kuralı) {lean="none: Mathlib has no intuitionistic arithmetic"}
$P(\vec{x}, y)$ niceleyicisiz bir formül olsun. $\mathsf{HA} \vdash \neg \neg \exists y \, P(\vec{x}, y)$ ise $\mathsf{HA} \vdash \exists y \, P(\vec{x}, y)$.
:::

::: proof
$C$, $\exists y \, P(\vec{x}, y)$ formülünün kendisi olsun. $y$ değişkeni $C$'de bağlıdır, bu yüzden varsayımı önce $C$'de geçmeyen bir $z$ bağlı değişkeniyle, $\neg \neg \exists z \, P(\vec{x}, z)$ olarak yazarız. @lem:dial-friedman lemmasının 2. maddesi gereğince $\mathsf{HA}$ şu çeviriyi ispatlar:
$$ \bigl( (\exists z \, P(\vec{x}, z))^C \rightarrow C \bigr) \rightarrow C . $$
$(\exists z \, P(\vec{x}, z))^C \rightarrow C$ öncülünü gösteririz. $(\exists z \, P)^C$ formülü $\exists z \, P^C$'dir ve madde 3 gereğince $\exists z \, (P \vee C)$'ye denktir. Burada $z$, $C$'de serbest değildir, dolayısıyla $\exists z \, (P \vee C)$, $\exists z \, P \vee C$'ye denktir. $\exists z \, P$ formülü, bağlı değişkeninin adı başka olan $C$'dir; demek ki elimizde $C \vee C$ vardır ve bu $C$'yi gerektirir. Öncül böylece türetilebilir ve $C$ çıkar. $\vec{x}$ değişkenleri her zaman serbest kalır. Onlar parametredir.
:::

::: theorem thm:dial-pi2-conservation (Aynı $\Pi_2$ cümleleri) {lean="none: Mathlib has no intuitionistic arithmetic"}
$P(\vec{x}, y)$ niceleyicisiz bir formül olsun. O zaman ancak ve ancak $\mathsf{HA} \vdash \forall \vec{x} \, \exists y \, P(\vec{x}, y)$ ise $\mathsf{PA} \vdash \forall \vec{x} \, \exists y \, P(\vec{x}, y)$.
:::

::: proof
Yönlerden biri, $\mathsf{HA}$, $\mathsf{PA}$'nın bir parçası olduğundan geçerlidir. Öbürü için $\mathsf{PA} \vdash \exists y \, P(\vec{x}, y)$ olsun. @thm:dial-negative gereğince $\mathsf{HA}$, $\neg \forall y \, \neg P^N$'yi ispatlar. Şimdi $P^N$, $\mathsf{HA}$'da $P$'ye denktir, çünkü ikisi de niceleyicisiz formüllerdir ve klasik olarak denktir (@lem:dial-decidable). $\neg \forall y \, \neg P$ de $\neg \neg \exists y \, P$'yi gerektirir: $\neg \exists y \, P$ ise her $y$ için $\neg P$. Demek ki $\mathsf{HA} \vdash \neg \neg \exists y \, P(\vec{x}, y)$. Markov kuralı $\mathsf{HA} \vdash \exists y \, P(\vec{x}, y)$'yi verir ve $\forall \vec{x}$ niceleyicilerini öne koyabiliriz.
:::

Bu, @sec:hilp-relative kısmında verilen sözü tutar. “$e$ programı her girdide durur” cümleleri $\forall x \, \exists s \, \mathrm{Run}(\bar{e}, x, s)$ biçimindedir. $\mathsf{HA}$ için *ispatlanabilir biçimde tam* sözünü aynı anlamda kullanırız: bir $e$ programı fonksiyonu hesaplar ve $\mathsf{HA}$ bu cümleyi $e$ için ispatlar. Demek ki $\mathsf{PA}$ ve $\mathsf{HA}$'nın ispatlanabilir biçimde tam fonksiyonları aynıdır (@def:ptot-provably-total) ve Bölüm 5'in bütün sınırları ikisi için de geçerlidir. Bütün adımlar türetimleri ilkel özyinelemeli tariflerle değiştirir, bu yüzden teoremi $\mathsf{PRA}$ ispatlar.

@cor:dial-church-rule ile birlikte birinci hedefe ulaştık: $\forall x \, \exists y \, P(x, y)$'nin $\mathsf{PA}$ içindeki klasik bir ispatından, $x$'ten $y$'yi bulan bir program elde ederiz. Aşağıda bu hile somut bir ispatta iş başındadır (@fig:dial-friedman).

::: example ex:dial-divisor (Bir çelişkiyle ispat bir bölen bulur)
$n \ge 2$ için $P(d)$ şu formül olsun: “$d \ge 2$, $d$ $n$'yi böler ve $2 \le e < d$ olan hiçbir $e$ $d$'yi bölmez”. Demek ki $\exists d \, P(d)$, $n$'nin bir asal böleni olduğunu söyler. $e$ üzerindeki niceleyici sınırlıdır, bu yüzden $P$'yi niceleyicisiz bir formül gibi ele alabiliriz. Çelişkiyle bir ispat şöyledir.

*Hiçbir $d$'nin $P$'yi sağlamadığını varsayalım. $k$ üzerinde tümevarımla şunu gösteririz: $2 \le d \le k$ olan hiçbir $d$ $n$'yi bölmez. $k = 0$ için böyle bir $d$ yoktur. İddia $k$ için sağlansın ve $d = k + 1 \ge 2$ sayısının $n$'yi böldüğünü varsayalım. Varsayım gereğince $P(d)$ yanlıştır, demek ki $2 \le e < d$ olan bir $e$ $d$'yi böler. O zaman $e$ $n$'yi böler ve $e \le k$. Bu, $k$ için iddiayla çelişir. Demek ki iddia bütün $k$'ler için, $k = n$ için de sağlanır. Ama $n$ $n$'yi böler. Çelişki.*

Şimdi $\bot$'nin yerine $C = \exists d \, P(d)$ koyun. “Hiçbir $d$ $P$'yi sağlamaz” varsayımı “her $d$ için, $P(d)$ ise $C$” olur. Bu bir teoremdir, bir varsayım bile değildir. $k$ için iddia, “$2 \le d \le k$ olan ve $n$'yi bölen her $d$, $C$'ye götürür” olur. Adımı yeniden okuyun. $d = k + 1$ $n$'yi bölüyorsa ya $P(d)$ sağlanır ve $d$ $C$ için bir tanıktır ya da bir $e$ vardır ve iddiayı daha küçük olan $e$ sayısı için kullanırız. Son satır şu olur: $n$ $n$'yi böler, demek ki elimizde $C$ vardır.

Sonuç, özyinelemeli bir programdır. $d = n$ ile başlayın. $d$'nin $2 \le e < d$ olan bir $e$ böleni varsa $e$'ye gidin. Yoksa cevap $d$'dir. Her seferinde böyle $e$'lerin en büyüğünü alırsak $n = 60$ için çalışma $60, 30, 15, 5$ olur ve cevap 5'tir.
:::

::: figure fig:dial-friedman {fig=f13-dial-friedman width=0.95}
@ex:dial-divisor içindeki ispatın çeviriden önceki ve sonraki hâli. Solda ispat yanlışla biter. Sağda, yanlışın durduğu her yerde $C$ iddiası durur. En üstteki varsayım bir teorem olmuştur ve bölenler zinciri bir tanıkla biter.
:::

## Kural ve ilke

@thm:dial-markov-rule, ispatlar hakkında bir ifadedir: $\neg \neg \exists y \, P$'nin varsayımsız bir ispatı varsa $\exists y \, P$'nin de vardır. Bir aksiyom da isteyebiliriz.

::: definition def:dial-markov-principle (Markov ilkesi) {lean="none: Mathlib has no intuitionistic arithmetic"}
Şu aksiyom şemasına **Markov ilkesi** (Markov's principle) denir:
$$ \forall \vec{x} \, \bigl( \neg \neg \exists y \, P(\vec{x}, y) \rightarrow \exists y \, P(\vec{x}, y) \bigr) , \qquad P \text{ niceleyicisiz} . $$
:::

$P(e, x, y) = \mathrm{Run}(e, x, y)$ için şunu söyler: sonsuza kadar çalışması olanaksız olan bir program durur. Rusya'da A. A. Markov'un okulu onu kabul etti. Bir arama başarısız olamıyorsa aramaya başlayın, bir şey bulursunuz. Brouwer onu kabul etmedi, çünkü varsayım süre için hiçbir sınır vermez.

Bu şemanın bütün formülleri $\mathsf{PA}$'nın teoremleridir ve gerçeklenirler. Bir gerçekleyici $y = 0, 1, 2, \dots$ değerlerini arar ve $P$'yi sağlayan ilk $y$'de durur. Ama hepsi $\mathsf{HA}$'nın teoremi değildir (@exr:dial-markov-modified). Demek ki $\mathsf{HA}$ kural altında kapalıdır ve ilkeyi ispatlamaz. Bu bir çelişki değildir. Kural, $\neg \neg \exists y \, P$'nin bir ispatıyla başlar ve ondan yeni bir ispat kurar. İlke ise koşullu önermeyi her $\vec{x}$ için, elimizde öncülünün bir ispatı olmadığı zaman da iddia eder.

::: pitfall pit:dial-three-quantifiers (Bir niceleyici daha olunca tanık yok)
Teorem $\forall \exists$'te durur. $\exists s \, \forall t \, \bigl( \mathrm{Run}(e, e, t) \rightarrow \mathrm{Run}(e, e, s) \bigr)$ formülü her $e$ için $\mathsf{PA}$'nın bir teoremidir: $e$, $e$ girdisinde duruyorsa doğru $s$'yi, durmuyorsa herhangi bir $s$'yi alın. Ama $\mathsf{HA}$, $\forall e \, \exists s \, \forall t \, (\cdots)$'yi ispatlamaz, çünkü $e$'den $s$'ye hesaplanabilir bir fonksiyon durma problemine karar verirdi. Yukarıdaki ispatta $\exists$'in altındaki formül karar verilebilir olmalıdır ve $\forall t \, (\cdots)$ böyle değildir. @exr:dial-friedman-limit tam olarak hangi adımın bozulduğunu bulur.
:::

::: check chk:dial-friedman

1. $(\neg \neg (x = 0))^C$'yi açık yazın ve @lem:dial-friedman lemmasının 3. maddesiyle sadeleştirin.
2. @ex:dial-divisor içindeki programı $n = 84$ için, her seferinde en büyük bölenle çalıştırın.
3. @thm:dial-markov-rule ispatı, $z$'nin $C$'de serbest olmadığını nerede kullanır?
:::
