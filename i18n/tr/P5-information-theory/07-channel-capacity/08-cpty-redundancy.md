---
title: Kaynağı bilmemenin bedeli bir kapasitedir
source: content/P5-information-theory/07-channel-capacity/08-cpty-redundancy.md
source_hash: "1c763458"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kodlayıcı, sonlu bir $\mathcal{X}$ kümesinden bir $x$ kelimesini saklamak zorundadır. Kelime sonlu sayıda kaynağın birinden gelir ve kodlayıcı kaynakların listesini bilir, ama hangisinin iş başında olduğunu bilmez. Bölüm 5 gereğince bir kod, bütün kelime için yaklaşık iki bit farkıyla, $\mathcal{X}$ üzerinde bir $q$ dağılımıdır: $x$ kelimesinin maliyeti yaklaşık $\log \frac1{q(x)}$ bittir.

Sonlu bir $\Theta$ kümesindeki $\theta$'lar için $p_\theta$, kaynakların dağılımları olsun. İş başında olan kaynak $\theta$ ise ortalama maliyet, @eq:mutu-cross gereğince $H(p_\theta) + D(p_\theta \,\Vert\, q)$'dur. Iraksama, yanlış dağılımın ek bedelidir ve ona $q$'nun $p_\theta$ için *fazlalığı* deriz. Kodlayıcı her kaynak için iyi olan tek bir $q$ dağılımı ister. Demek ki kaynağı bilmemenin bedeli şudur:
$$ R(\Theta) = \min_{q} \max_{\theta \in \Theta} D(p_\theta \,\Vert\, q) . $$ {#eq:cpty-price}

Bunu @eq:cpty-minimax ile karşılaştırın. $p_\theta$ dağılımları, her kaynak için bir satırı olan bir matrisin satırlarıdır. $\Theta$'dan $\mathcal{X}$'e bir kanal oluştururlar: girdi kaynağın adı, çıktı kelimedir. Bu kanaldan kimse bir şey göndermez. Ama formül aynıdır.

::: theorem thm:cpty-redundancy (Fazlalık-kapasite teoremi) {lean="none: not in Mathlib"}
$(p_\theta)_{\theta \in \Theta}$, sonlu bir $\mathcal{X}$ kümesi üzerindeki dağılımların sonlu bir ailesi olsun. @eq:cpty-price içindeki minimum vardır ve $R(\Theta)$, $\theta \mapsto p_\theta$ kanalının kapasitesidir. $w$ bu kanalın en iyi bir girdi dağılımıysa
$$ q^* = \sum_{\theta} w(\theta) \, p_\theta $$
karışımı, minimuma ulaşan tek dağılımdır. $w(\theta) > 0$ olan her kaynağın fazlalığı $D(p_\theta \,\Vert\, q^*) = R(\Theta)$'dır.
:::

::: proof
$q^*$, $w$'nin çıktı dağılımı olduğundan ilk iddialar bu kanal için @cor:cpty-minimax sonucudur. Son iddia @thm:cpty-kkt teoremidir.
:::

Bu, sonlu aileler için **fazlalık-kapasite teoremi**dir (redundancy-capacity theorem). Riskin nasıl dağıtılacağını söyler. Kaynakları $w$ ağırlıklarıyla karıştırın ve karışım gerçek kaynakmış gibi kodlayın. Ağırlıklar kaynaklar hakkında bir inanç değildir. Hiçbir kaynak ötekilerden daha pahalı olmayacak biçimde seçilirler ve zaten ucuz olan bir kaynak 0 ağırlığını alır.

Teorem bedeli de sınırlar. @thm:cpty-exists gereğince $R(\Theta) \le \log |\Theta|$'dır. Bu, herkesin aklına gelen bir planın maliyetidir: önce kaynağın adını söyleyin, sonra onun kendi kodunu kullanın. Kapasite, iyi bir kodlayıcının $\log |\Theta|$'nın ne kadarını tasarruf ettiğini söyler. İki kaynağın kelimeleri birbirinden neredeyse ayırt edilemiyorsa kaynağın adına da neredeyse gerek yoktur.

## İki para

Kelime, 0.4 ya da 0.6 olasılıkla 1 gösteren bir madenî paranın $n$ atışının sonucu olsun. $n = 1$ için $\theta \mapsto p_\theta$ kanalı, gürültüsü 0.4 olan ikili simetrik kanaldır ve bedel $1 - h(0.4) = 0.029$ bittir. Büyük $n$ için kelime hangi para olduğunu gösterir ve paranın adını söylemenin bedelini, yani 1 biti bekleriz.

::: proposition prop:cpty-two-coins (Harfleri bağımsız olan iki kaynak) {lean="none: not in Mathlib"}
$p \ne q$, sonlu bir küme üzerinde dağılımlar ve $R_n$, iki kaynak $p^n$ ve $q^n$ için @eq:cpty-price bedeli olsun. $\varrho = \sum_x \sqrt{p(x) q(x)}$ olsun. O zaman $\varrho < 1$ ve
$$ 1 - \frac{3}{\sqrt2 \, \ln 2} \, \varrho^n \le R_n \le 1 \qquad \text{şunların her biri için: } n \ge 1 . $$ {#eq:cpty-two-sources}
:::

::: proof
Üst sınır $\log 2$'dir. Her harf için $\sqrt{p(x) q(x)} \le \frac12 (p(x) + q(x))$'tir ve eşitlik yalnızca $p(x) = q(x)$ ise geçerlidir. Dağılımlar farklıdır, dolayısıyla $x$ üzerinden toplam $\varrho < 1$ verir.

Alt sınır için her kaynağa $\frac12$ ağırlığını verin. $\theta$ kaynak, $X^n$ kelime olsun. @thm:cpty-redundancy gereğince $R_n \ge I(\theta; X^n) = 1 - H(\theta \mid X^n)$'dir. $x$ kelimesinin olasılığı $m(x) = \frac12 (p^n(x) + q^n(x))$'tir. $m(x) > 0$ olan bir kelime verildiğinde birinci kaynağın olasılığı $u = \frac{p^n(x)}{2 m(x)}$, $\theta$'nın entropisi ise $h(u)$'dur.

$h$ için bir sınıra ihtiyacımız var. $v = \min(u, 1 - u)$ olsun. @eq:entr-small gereğince $v \ln \frac1v \le 2 \sqrt v$'dir. $s = \frac1{1 - v}$ ile $\ln s \le s - 1$ eşitsizliği de $(1 - v) \ln \frac1{1 - v} \le v \le \sqrt v$ verir. $\max(u, 1 - u) \ge \frac12$ olduğundan $v \le 2 u (1 - u)$'dur. Birlikte
$$ h(u) \le \frac{3 \sqrt v}{\ln 2} \le \frac{3 \sqrt2}{\ln 2} \sqrt{u (1 - u)} = \frac{3 \sqrt2}{\ln 2} \cdot \frac{\sqrt{p^n(x) q^n(x)}}{2 m(x)} . $$
$m(x)$ ile çarpın ve bütün kelimeler üzerinden toplayın. $\sqrt{p^n(x) q^n(x)}$'in bütün kelimeler üzerinden toplamı $\varrho^n$'dir, çünkü bir harf üzerinden alınan $n$ toplamın çarpımıdır. Demek ki $H(\theta \mid X^n) \le \frac{3 \sqrt2}{2 \ln 2} \varrho^n = \frac3{\sqrt2 \ln 2} \varrho^n$'dir.
:::

0.4 ve 0.6 paraları için $\varrho = 2 \sqrt{0.24} = 0.980$'dir. Kesin bedeller $n = 1$ için 0.029, $n = 10$ için 0.247, $n = 50$ için 0.729 ve $n = 100$ için 0.917 bittir. @fig:cpty-redundancy bunları gösteriyor.

::: figure fig:cpty-redundancy {fig=p5-cpty-redundancy width=0.8}
İki paradan hangisinin $n$ kez atıldığını bilmemenin bedeli. Üst eğri: olasılıkları 0.4 ve 0.6 olan paralar. Alt eğri: 0.5 ve 0.6. İki bedel de 1 bitin altında kalır.
:::

0.4 ve 0.6 paraları için en iyi ağırlıklar eşittir. İki paranın yerini değiştirir ve bütün kelimelerde 0 ile 1'in de yerini değiştirirsek kanal değişmez. Demek ki $I$, $(w, 1 - w)$ ve $(1 - w, w)$ ağırlıkları için aynı değeri alır ve @thm:mutu-concave-convex gereğince $(\frac12, \frac12)$ ağırlıkları en az her ikisi kadar iyidir. 0.5 ve 0.6 paraları için böyle bir simetri yoktur ve şekildeki bedeller bilgisayarla bulunmuştur.

İki paranın bedeli, her uzunluktaki metinler için en çok 1 bittir. @sec:lziv-redundancy kısmında kodlayıcı olasılığı hiç bilmiyordu, dolayısıyla $\theta$, $[0, 1]$ içinde herhangi bir sayı olabiliyordu. Bölüm 6, o zaman bedelin $n$ ile sınırsız olarak, yaklaşık $\frac12 \log n$ gibi büyüdüğünü ispatlar. Daha uzun bir kelime, $\theta$'nın daha çok değerini birbirinden ayırt edebilir.

::: check chk:cpty-redundancy
1. Kaynaklar $p_1 = (1, 0, 0)$, $p_2 = (0, 1, 0)$ ve $p_3 = (0, 0, 1)$'dir. $R(\Theta)$'yı ve en iyi $q$'yu bulun.
2. Bu üçüne dördüncü bir $p_4 = (\frac13, \frac13, \frac13)$ kaynağı ekleyin. Ne değişir?
3. Bir kodlayıcı, $k$ kaynaklı bir aile için eşit ağırlıklı karışımı kullanıyor. Hiçbir kaynağın fazlalığının $\log k$'nin üstünde olmadığını gösterin.
:::
