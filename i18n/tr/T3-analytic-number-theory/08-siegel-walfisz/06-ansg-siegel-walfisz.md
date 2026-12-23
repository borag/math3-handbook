---
title: "Siegel ve Walfisz teoremi"
source: content/T3-analytic-number-theory/08-siegel-walfisz/06-ansg-siegel-walfisz.md
source_hash: "9fac2bcd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Daha iyi sınırın kazandırdığı

$\log x = 10^4$ ve $q = \log^4 x = 10^{16}$ olsun ve $q$ modülüne göre bir $\beta_1$ sıfırı olduğunu varsayın. Terimi $e^{-(1 - \beta_1) \log x}$ çarpı paydır. Bütün sabitleri ve $q$'nun logaritmalarını dışarıda bırakıyoruz. $1 - \beta_1 = q^{-1/2}$ için bu üs $-0.0001$'dir ve kötü terim pay kadar büyüktür. $1 - \beta_1 = q^{-1/16}$ için üs $-1000$'dir.

Siegel teoremiyle $\varepsilon$ üssünü $A$'dan sonra seçebiliriz. $q = (\log x)^A$ ve $\varepsilon = \frac{1}{4A}$ için kötü terim yaklaşık $e^{-(\log x)^{3/4}}$'tür ve zaten elimizde olan hata teriminden küçüktür.

## Teorem

::: theorem thm:ansg-siegel-walfisz (Siegel ve Walfisz)
$\kappa$, @eq:ansg-kappa ile verilen sabit ve $A > 0$ olsun. Bütün $x \ge 3$, $1 \le q \le (\log x)^A$ ve $\gcd(a, q) = 1$ için şu geçerlidir:
$$ \psi(x; q, a) = \frac{x}{\varphi(q)} + O_A\big( x e^{-\kappa \sqrt{\log x}} \big) . $$ {#eq:ansg-siegel-walfisz}
Aynısı $\theta(x; q, a)$ için de geçerlidir ve
$$ \pi(x; q, a) = \frac{\operatorname{li}(x)}{\varphi(q)} + O_A\big( x e^{-\kappa \sqrt{\log x}} \big) . $$ {#eq:ansg-siegel-walfisz-pi}
Hata terimlerindeki sabitler yalnızca $A$'ya bağlıdır. $A \ge 1$ için bu ispat onları hesaplamanın hiçbir yolunu vermez.
:::

::: proof
*Büyük $x$ yeter.* Öyle bir $x_0(A)$ vardır ki bütün $x \ge x_0(A)$ için $(\log x)^A \le e^{\sqrt{\log x}}$'tir. $3 \le x < x_0(A)$ için @eq:ansg-siegel-walfisz formülünün iki tarafı da sınırlıdır ve büyük bir sabit yeter. $x \ge x_0(A)$ olsun. O zaman @thm:ansg-exceptional teoremini kullanabiliriz.

*Bir istisnai sıfır olmadan* iddia @eq:ansg-no-exception formülüdür ve sabit $A$'ya bağlı bile değildir.

*Bir $\beta_1$ istisnai sıfırıyla* @eq:ansg-exceptional formülünün ikinci terimini sınırlamamız gerekir. $\beta_1 > \frac12$ olduğundan bu terim en çok $2 x^{\beta_1}$'dir. $\varepsilon = \frac{1}{4A}$ ile @cor:ansg-zero gereğince, şunu sağlayan bir $C = C(\varepsilon) > 0$ vardır:
$$ (1 - \beta_1) \log x \ge C q^{-\varepsilon} \log x \ge C (\log x)^{3/4} . $$
$u = (\log x)^{1/4}$ olsun. $u > 0$'ın $\kappa u^2 - C u^3$ fonksiyonu $u = \frac{2\kappa}{3C}$'de en büyüktür ve oradaki değeri $\frac{4 \kappa^3}{27 C^2}$'dir. Buradan şu çıkar:
$$ 2 x^{\beta_1} \le 2 x e^{-C (\log x)^{3/4}} \le 2 \exp\Big( \frac{4 \kappa^3}{27 C^2} \Big) \, x e^{-\kappa \sqrt{\log x}} . $$ {#eq:ansg-bad-term-small}

*$\theta$ ve $\pi$ fonksiyonları.* $\psi(x; q, a) - \theta(x; q, a)$ farkı en çok, $k \ge 2$ olan $p^k \le x$ kuvvetleri üzerinden $\log p$'nin toplamıdır. Bu $O(\sqrt x \log x)$'tir. $\pi$ için kısmi toplamayı kullanırız ve bir zorluk vardır: küçük $t$ için $q$ modülü $(\log t)^A$'dan büyük olabilir, dolayısıyla ilk kısım uygulanamaz. $t \ge \sqrt x$ için $A$ yerine $A + 1$ ile uygulanır ve daha küçük $t$'ler yalnızca $O(\sqrt x)$ ekler. Ayrıntılar @exr:ansg-pi-form alıştırmasında isteniyor.
:::

Bu, **Siegel-Walfisz teoremi**dir (Siegel-Walfisz theorem). Önce $A$ sabitlenir, sonra $x$ büyür: teorem $q = e^{\sqrt{\log x}}$ üzerine hiçbir şey söylemez. $\kappa$ sabiti bütün $A$'lar için aynıdır ve hesaplanabilir. Bilinmeyen her şey $O_A$'nın sabitindedir, çünkü @eq:ansg-bad-term-small içindeki $C$'nin ne kadar küçük olduğunu hiç kimse bilmiyor.

*Etkin kısım.* $A < 1$ için @cor:ansg-zero yerine @prop:anzr-effective kullanılabilir. O zaman $(1 - \beta_1) \log x$, en az bir sabit çarpı $\frac{(\log x)^{1 - A/2}}{(\log \log x)^3}$'tür ve bu, yeterince büyük bütün $x$'ler için $\kappa \sqrt{\log x}$'ten büyüktür. Demek ki $A < 1$ için bütün sabitler hesaplanabilir. $1 \le A < 2$ için aynı düşünce, daha büyük bir hatayla etkin bir teorem verir; örneğin, sabit tutulan bir $\delta < 1 - \frac A2$ için $x \exp( -(\log x)^\delta )$.

## Aritmetik dizilerde Möbius fonksiyonu

::: corollary cor:ansg-mobius (Bir karakterle Möbius fonksiyonu)
$A > 0$ olsun. Bütün $x \ge 3$, bütün $q \le (\log x)^A$ ve $q$ modülüne göre, esas karakter de içinde olmak üzere, her $\chi$ karakteri için şu geçerlidir:
$$ \sum_{n \le x} \mu(n) \chi(n) = O_A\big( x e^{-\kappa \sqrt{\log x}} \big) . $$ {#eq:ansg-mobius}
$\gcd(a, q) = 1$ için, $n \equiv a \pmod q$ olan $n \le x$'ler üzerinden $\mu(n)$'nin toplamının sınırı aynıdır. $A \ge 1$ için bu ispat sabitleri hesaplamanın hiçbir yolunu vermez.
:::

*Plan.* İkinci iddia birinciden diklikle çıkar. $\chi \neq \chi_0$, $L = \log x$ ve $T = e^{\sqrt L}$ olsun. Perron formülü $\frac{x^s}{s \, L(s, \chi)}$'nin bir integralini verir ve onu $\sigma_1 = 1 - \frac{c}{2 \log(q(T + 2))}$'ye kaydırırız. Yeni kenarlarda @prop:anzr-bounds-l, $s$ bir $\beta_1$ istisnai sıfırının yakınında olmadığı sürece, $\frac{1}{L(s, \chi)}$'yi $O(\sqrt L)$ ile sınırlar. Burada Siegel teoremi yeniden devreye girer: büyük $x$ için $1 - \beta_1 \ge C L^{-1/4}$ olduğunu söyler, $1 - \sigma_1$ ise yalnızca $L^{-1/2}$ büyüklüğündedir. Demek ki $\beta_1$ yeni doğrunun çok solundadır ve geçilecek bir kutup yoktur. $\chi_0$ ve $q = 1$ için Bölüm 7'deki $M(x)$ sınırı kullanılır. Ayrıntılar @exr:ansg-mobius alıştırmasındadır.

::: check chk:ansg-siegel-walfisz
1. @thm:ansg-siegel-walfisz, $q = 1$ için ne söyler? O zaman sabiti etkin midir?
2. $A = 3$ için @prop:anzr-effective kullanırsak ispat nerede bozulur?
3. $q \le (\log x)^A$ olsun. $x$ büyükse @eq:ansg-siegel-walfisz içindeki hata, $\frac{x}{\varphi(q)}$ payının sabit tutulan her kesrinden neden küçüktür?
:::
