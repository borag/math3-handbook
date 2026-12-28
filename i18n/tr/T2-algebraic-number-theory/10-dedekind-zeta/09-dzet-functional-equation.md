---
title: "Bütün düzlem"
source: content/T2-algebraic-number-theory/10-dedekind-zeta/09-dzet-functional-equation.md
source_hash: "1d985fc7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İspatlarımız $\zeta_K(s)$'yi yalnızca $\operatorname{Re} s > 1 - \frac1n$ için kullandı. Fonksiyon bütün düzlemde vardır ve bir simetrisi vardır. Bu kısım ispatsız olgular ve tek bir sanı ifade eder. Bu ciltte daha sonra gelen hiçbir şey bunlara dayanmaz.

## Fonksiyonel denklem

İmzası $(r_1, r_2)$ olan bir $K$ sayı cismi için şunu koyun:
$$ \Lambda_K(s) = \lvert d_K\rvert^{s/2}\bigl(\pi^{-s/2}\,\Gamma(\tfrac s2)\bigr)^{r_1}\bigl((2\pi)^{-s}\,\Gamma(s)\bigr)^{r_2}\,\zeta_K(s) . $$
Her gerçek gömme için ve her karmaşık gömme çifti için birer çarpan vardır.

::: theorem thm:dzet-functional-equation (Hecke) {lean="none: the functional equation of the Dedekind zeta function needs the theta function argument of Hecke, which Mathlib does not have"}
$\zeta_K$ fonksiyonu $\mathbb{C} \setminus \{1\}$ üzerinde holomorf bir fonksiyona genişler ve şu geçerlidir:
$$ \Lambda_K(s) = \Lambda_K(1 - s) . $$ {#eq:dzet-functional-equation}
:::

Bu teoremi ispatsız ifade ediyoruz [@hecke1917; @neukirch1999]. $K = \mathbb{Q}$ için bu, $\zeta(s)$'nin fonksiyonel denklemidir. Denklem $s = 1$'deki kutbu $s = 0$ noktasına taşır ve sınıf sayısı formülünün en kısa biçimi oradadır.

::: example ex:dzet-at-zero ($s = 0$'da formül)
$s \to 0$ olsun. @eq:dzet-functional-equation ve $1$'deki rezidü gereğince, $\Gamma(\frac12) = \sqrt\pi$ ile, şu geçerlidir:
$$ \Lambda_K(s) \sim \lvert d_K\rvert^{1/2}(2\pi)^{-r_2} \cdot \frac{h_K\kappa_K}{-s} = -\frac{2^{r_1}h_KR_K}{w_K} \cdot \frac1s . $$
Öte yandan $\Gamma(\frac s2) \sim \frac2s$ ve $\Gamma(s) \sim \frac1s$'dir, dolayısıyla $\Lambda_K(s) \sim 2^{r_1}s^{-r_1-r_2}\zeta_K(s)$ olur. Dolayısıyla şu geçerlidir:
$$ \zeta_K(s) \sim -\frac{h_KR_K}{w_K}\,s^{r_1+r_2-1} . $$ {#eq:dzet-at-zero}
Diskriminant ve $\pi$'nin bütün kuvvetleri gitmiştir. Sıfırın mertebesi, birimler grubunun rankıdır. $K = \mathbb{Q}$ için $\zeta(0) = -\frac12$ elde ederiz.
:::

## Başka tam sayılardaki değerler

::: example ex:dzet-value-two ($\mathbb{Q}(\sqrt5)$ için $2$'deki değer)
Burada $\zeta(2) = \pi^2/6$ ile $\zeta_K(2) = \zeta(2)L(2, \chi_5)$'tir. Bir seriyi ispatsız kullanıyoruz: $0 \leq x \leq 1$ için $\cos(2\pi mx)/m^2$'nin $m \geq 1$ üzerinden toplamı $\pi^2(x^2 - x + \frac16)$'dır. @thm:dzet-finite-formula teoreminin ispatındaki gibi, Gauss toplamı şunu verir:
$$ \sqrt5\,L(2, \chi_5) = \sum_{a=1}^{4}\chi_5(a)\,\pi^2\left(\frac{a^2}{25} - \frac a5 + \frac16\right) = \frac{4\pi^2}{25} . $$
Dolayısıyla $\zeta_K(2) = \frac{\pi^2}{6} \cdot \frac{4\pi^2}{25\sqrt5} = \frac{2\pi^4}{75\sqrt5} = 1.1616\ldots$ olur. Fonksiyonel denklem bunu bir rasyonel sayıya dönüştürür: $\zeta_K(-1) = \frac{1}{30}$.
:::

## Sıfırlar ve $h_KR_K$'nin büyüklüğü

Euler çarpımı gereğince $\zeta_K$'nin $\operatorname{Re} s > 1$ olan hiçbir sıfırı yoktur. *Genelleştirilmiş Riemann hipotezi*, her $K$ sayı cismi için, $\zeta_K$'nin $0 < \operatorname{Re} s < 1$ olan her $s$ sıfırının $\operatorname{Re} s = \frac12$ koşulunu sağladığı sanısıdır. Aralık 2026 itibarıyla, $K = \mathbb{Q}$ için bile hakem değerlendirmesinden geçmiş bir ispatı yoktur. OpenAI'ın 11 Aralık 2026 tarihli bir ön baskısı, onu her sayı cismi için öne sürüyor [@openai2026da]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz. Sınıf grupları için programlar bu hipotezi kullanır (Bölüm 6).

Sınıf sayısı formülü $h_KR_K$'yi $\sqrt{\lvert d_K\rvert}$ ile karşılaştırır. Rezidü, $w_K$ ile $2$ ve $\pi$'nin kuvvetleri farkıyla, bu ikisinin oranıdır ve aşağıdaki koşul altında logaritması $\log\sqrt{\lvert d_K\rvert}$'nin yanında küçüktür [@brauer1947a].

::: theorem thm:dzet-brauer-siegel (Brauer ve Siegel) {lean="none: Mathlib does not have the theorem of Brauer and Siegel"}
$K_1, K_2, \dots$, $\mathbb{Q}$'nun, dereceleri $n_i$ ve diskriminantları $d_i$ olan ve $n_i/\log\lvert d_i\rvert \to 0$ koşulunu sağlayan Galois genişlemeleri olsun. O zaman şu geçerlidir:
$$ \frac{\log(h_{K_i}R_{K_i})}{\log\sqrt{\lvert d_i\rvert}} \longrightarrow 1 . $$
:::

Bu da ispatsız ifade edilmiştir. Sanal kuadratik cisimler için $R_K = 1$'dir ve teorem, $h(d)$'nin yaklaşık olarak $\sqrt{\lvert d\rvert}$ gibi büyüdüğünü söyler. Bu, @sec:qfld-euler kısmındaki Siegel teoremidir. Gerçek kuadratik cisimler için yalnızca $h\log\varepsilon$'dan söz eder. Bunların sonsuz sayıdasının sınıf sayısının $1$ olup olmadığını açık bırakır.

::: check chk:dzet-functional-equation
1. Hangi sayı cisimleri için $\zeta_K(0) \neq 0$'dır? $\mathbb{Q}(i)$ için değeri bulun.
2. @ex:dzet-value-two içindeki $\frac{4}{25}$ toplamını kontrol edin.
3. @thm:dzet-brauer-siegel neden gerçek kuadratik cisimler için $h(d) \to \infty$ olduğunu söylemez?
:::
