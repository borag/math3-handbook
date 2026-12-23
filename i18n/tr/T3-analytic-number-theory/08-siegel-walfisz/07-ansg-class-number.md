---
title: "Sınıf sayıları"
source: content/T3-analytic-number-theory/08-siegel-walfisz/07-ansg-class-number.md
source_hash: "7014bd0f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Formları saymak

Siegel teoremi eski bir soru için yapıldı. Gauss, $a, b, c$ tam sayılarıyla ve sabit tutulan bir $D = b^2 - 4ac$ diskriminantıyla $a X^2 + b XY + c Y^2$ formlarını inceledi. $D < 0$ ve $a > 0$ için her form sınıfında küçük katsayılı tek bir form buldu. Böyle bir forma *indirgenmiş* denir. İndirgenmiş formlar şu koşulları sağlayan $(a, b, c)$ üçlüleridir:
$$ b^2 - 4ac = D , \qquad -a < b \le a \le c , \qquad \text{ve } b \ge 0 \text{, eğer } a = c . $$ {#eq:ansg-reduced}
$D < 0$ bir temel diskriminant olsun. $h(D)$ *sınıf sayısı*, diskriminantı $D$ olan indirgenmiş formların sayısıdır. (O zaman bütün formlar ilkeldir: $d > 1$, $a$'yı, $b$'yi ve $c$'yi bölseydi $\frac{D}{d^2}$ de bir diskriminant olurdu ve bu, bir $D$ temel diskriminantı için olanaklı değildir.)

::: example ex:ansg-class-numbers (Elle iki sınıf sayısı)
$4ac = b^2 + |D| \le a^2 + |D|$ ve $c \ge a$'dan $a \le \sqrt{|D|/3}$ elde ederiz.

*$D = -23$.* Burada $a \le 2$'dir ve $b$ tek sayıdır. Demek ki $b = \pm 1$ ve $ac = \frac{1 + 23}{4} = 6$'dır. İndirgenmiş formlar $(1, 1, 6)$, $(2, 1, 3)$ ve $(2, -1, 3)$'tür ve $h(-23) = 3$'tür.

*$D = -163$.* Burada $a \le 7$'dir, dolayısıyla $b = \pm 1, \pm 3, \pm 5, \pm 7$'dir ve $ac = \frac{b^2 + 163}{4}$; $41$, $43$, $47$ ya da $53$'tür. Bunlar asaldır, dolayısıyla $a = 1$'dir. Geriye yalnızca $(1, 1, 41)$ kalır ve $h(-163) = 1$'dir.
:::

Dirichlet'nin analitik sınıf sayısı formülü bu sayımı bir L-değerine bağlar: her $D < -4$ temel diskriminantı için şu geçerlidir:
$$ L(1, \chi_D) = \frac{\pi \, h(D)}{\sqrt{|D|}} . $$ {#eq:ansg-class-formula}
$D = -3$ ve $D = -4$ için $h(D) = 1$'dir ve sağ taraf $3$'e ve $2$'ye bölünmelidir. Bu formülü aktarıyoruz. $D = -163$ için $\frac{\pi}{\sqrt{163}} = 0.246069\dots$, $D = -23$ için ise $\frac{3 \pi}{\sqrt{23}} = 1.965202\dots$ verir. Go paketi iki tarafı on basamakla karşılaştırır.

## Sınıf sayıları sonsuza gider

::: corollary cor:ansg-class-number (Sınıf sayısının büyümesi)
Her $\varepsilon > 0$ için öyle bir $C(\varepsilon) > 0$ vardır ki her $D < 0$ temel diskriminantı için şu geçerlidir:
$$ h(D) \ge C(\varepsilon) \, |D|^{\frac12 - \varepsilon} . $$ {#eq:ansg-class-number}
Demek ki $D \to -\infty$ için $h(D) \to \infty$ olur ve her $h$ sayısı yalnızca sonlu sayıda $D$'nin sınıf sayısıdır. $\varepsilon < \frac12$ için sabit etkin değildir.
:::

::: proof
@eq:ansg-class-formula gereğince bütün $D < 0$ için $h(D) \ge \frac{\sqrt{|D|}}{\pi} L(1, \chi_D)$'dir ve $D < -4$ için eşitlik geçerlidir. $\chi_D$ karakteri gerçektir ve $|D|$ modülüne göre ilkeldir. Demek ki iddiayı @thm:ansg-siegel verir.
:::

Öteki yönde @exr:ansg-upper-l-one, $D < -4$ için $h(D) \le \frac{\sqrt{|D|}}{\pi} (\log |D| + 2)$ verir. Demek ki $\log h(D) \sim \frac12 \log |D|$'dir. @fig:ansg-class-number bu büyümeyi gösterir.

::: figure fig:ansg-class-number {fig=t3-ansg-class-number width=0.95}
$-2000 \le D < 0$ temel diskriminantları için $h(D)$ sınıf sayısı (noktalar) ve $\frac{\sqrt{|D|}}{\pi}$ eğrisi (kesikli). $L(1, \chi_D) = 1$ ise nokta eğrinin üzerindedir. Çemberler $h(D) = 1$ olan dokuz diskriminantı işaretler.
:::

## Kapatılamayan sonlu bir liste

$|D| = 10^6$'ya kadar sınıf sayısı tam olarak şu dokuz sayı için $1$'dir: $D = -3, -4, -7, -8, -11, -19, -43, -67, -163$. @cor:ansg-class-number gereğince tam liste sonludur. Ama bu sonuç nerede durulacağını söylemez. Herhangi bir sınıra kadar yapılan bir aramadan sonra, onun ötesinde bir $D$ daha olabilirdi.

Tatuzawa teoremi buna yaklaşır. $h(D) = 1$ ve $D < -4$ ise $L(1, \chi_D) = \frac{\pi}{\sqrt{|D|}}$'dir. $\varepsilon = \frac14$ ile @thm:ansg-tatuzawa gereğince bu, en çok bir istisnayla, en az $\frac{1}{64 \cdot 7776} |D|^{-1/4}$'tür. Demek ki $|D| \le (64 \cdot 7776 \, \pi)^4 < 6 \cdot 10^{24}$'tür ve bu sınırın ötesinde sınıf sayısı $1$ olan en çok bir $D$ vardır. K. Heegner, A. Baker ve H. Stark onun var olmadığını başka yöntemlerle gösterdi [@heegner1952; @baker1966; @stark1967].

Bütün sınıf sayıları için bugün etkin bir teorem vardır. D. Goldfeld 1976'da, L-fonksiyonunun merkez noktasında mertebesi yeterince yüksek bir sıfırı olan bir eliptik eğrinin bütün $h(D)$'ler için etkin bir alt sınır verdiğini gösterdi [@goldfeld1976]. B. Gross ve D. Zagier, mertebesi $3$ olan, yeterince iyi bir eğri buldu [@gross1986].

::: theorem thm:ansg-goldfeld-gross-zagier (Goldfeld, Gross ve Zagier)
Hesaplanabilen öyle bir $C > 0$ sabiti vardır ki her $D < 0$ temel diskriminantı için şu geçerlidir:
$$ h(D) \ge \frac1C \, \log |D| \, \prod_{\substack{p \mid D \\ p \neq P}} \Big( 1 - \frac{\lfloor 2 \sqrt p \rfloor}{p + 1} \Big) , $$ {#eq:ansg-goldfeld-gross-zagier}
burada $P$, $D$'yi bölen en büyük asaldır. $C = 7000$ alınabilir.
:::

Bunu ispatlamıyoruz. İfade ve sabit [@oesterle1985, Théorème 1 ve Kısım 5.1] içindedir. Sınır Siegel'inkinden çok daha küçüktür: hemen hemen $\sqrt{|D|}$ yerine bir logaritma. Ama geriye sonlu bir arama bırakır. M. Watkins böyle bir sınırla ve başka fikirlerle $h(D) \le 100$ olan bütün $D$'leri buldu [@watkins2004].

::: check chk:ansg-class-number
1. $D = -15$ olan bütün indirgenmiş formları bulun.
2. Bütün $D < 0$ temel diskriminantları için $h(D) \ge \frac{1}{10} |D|^{1/4}$ olduğunun ispatlandığını varsayın. $h(D) = 1$ olan bütün $D$'ler için ne kadar uzağa kadar aramak gerekir?
3. @eq:ansg-goldfeld-gross-zagier içindeki çarpım neden pozitiftir?
:::
