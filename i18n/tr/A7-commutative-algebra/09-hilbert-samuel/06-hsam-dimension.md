---
title: "Boyut teoremi"
source: content/A7-commutative-algebra/09-hilbert-samuel/06-hsam-dimension.md
source_hash: "90bdf5f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üçgenin bir kenarı kaldı: boyutu $d$ olan bir halkanın $d$ üreteci olan bir tanım ideali vardır. Bölüm 7 bunu yükseklik teoreminin karşıtı olarak ispatladı. O ispat minimal asalları, sembolik kuvvetleri ve asaldan kaçınmayı kullanır, Hilbert fonksiyonu kullanmaz; dolayısıyla aşağıdaki argüman döngüsel değildir.

::: theorem thm:hsam-dimension (Yerel halkalar için boyut teoremi)
$(A, \mathfrak{m}, k)$ bir yerel Noether halkası olsun. O zaman şu olur:
$$ \dim A = d(A) = \delta(A) . $$
:::

::: proof
@prop:hsam-dim-le-d ve @prop:hsam-d-le-delta gereğince $\dim A \le d(A) \le \delta(A)$ olur ve bu sayılar sonludur. Geriye $\delta(A) \le \dim A$ olduğunu göstermek kalır. $d = \dim A$ koyun. $A$'nın her asalı $\mathfrak{m}$'nin içinde olduğundan bu, $\mathfrak{m}$'nin yüksekliğidir. @thm:kpit-converse gereğince, $\mathfrak{m}$ ideali $\mathfrak{q} = (x_1, \dots, x_d)$'yi içeren asallar arasında minimal olacak biçimde $x_1, \dots, x_d \in \mathfrak{m}$ vardır. Bütün asallar $\mathfrak{m}$'nin içindedir, dolayısıyla $\mathfrak{q}$'yu içeren biricik asal $\mathfrak{m}$'dir. O hâlde $\mathfrak{q}$, $d$ üreteci olan bir tanım idealidir ve $\delta(A) \le d$ olur. $d = 0$ için bu, $\mathfrak{q} = 0$'ın bir tanım ideali olduğunu söyler.
:::

::: lean thm:hsam-dimension
:::

Bu, **yerel halkalar için boyut teoremi**dir (dimension theorem for local rings). Üç kullanımı vardır. Bir tanım ideali boyutu yukarıdan, bir asal zinciri aşağıdan sınırlar, bir sayım ise onu kesin olarak verir. $R = k[x_1, \dots, x_r]_{(x_1, \dots, x_r)}$ için @prop:hsam-hypersurface-lengths önermesindeki sayının derecesi $r$'dir, dolayısıyla $\dim R = r$ olur. Orijinden geçen bir $R/(f)$ hiperyüzeyi için sayının derecesi $r - 1$'dir, çünkü iki binom katsayısının farkı baş terimi yitirir.

Teorem @sec:hsam-opening kısmındaki gözlemi de açıklar. $S$, $S_0 = k$ olan ve $S_1$'in sonlu sayıda elemanıyla üretilen bir dereceli halka, $A$ da onun $S_+$'da yerelleştirmesi olsun. @lem:hsam-vertex ve @eq:hsam-sum gereğince $\ell(A/\mathfrak{m}^n) = \sum_{i < n} H_S(i)$ olur. $P_S = 0$ ise büyük $n$ için $S_n = 0$ olur, dolayısıyla $A$ sonlu uzunlukludur ve $\dim A = 0$'dır. O zaman seri bir polinomdur ve kutbunun mertebesi $0$'dır. $P_S \ne 0$ ise @lem:hsam-difference şunu verir:
$$ \dim A = d(A) = \deg P_S + 1 , $$ {#eq:hsam-vertex-dimension}
bu, @thm:hsam-hilbert gereğince $\operatorname{HS}_S(t)$'nin $t = 1$'deki kutbunun $c$ mertebesidir. Burulmuş kübik için $P_S = 3n + 1$'dir, dolayısıyla bu eğri üzerindeki koni bir yüzeydir: tepe noktasındaki yerel halkasının boyutu $2$'dir.

Nakayama lemması gereğince $\mathfrak{m}$, $\dim_k \mathfrak{m}/\mathfrak{m}^2$ elemanla üretilir, daha azıyla üretilmez (A6, @prop:jrad-minimal-generators). Bu yüzden şu olur:
$$ \dim A = \delta(A) \le \dim_k \mathfrak{m}/\mathfrak{m}^2 . $$ {#eq:hsam-embedding}
Eşitliğin sağlandığı halkalar Bölüm 11'in konusudur.

## Modüller

::: corollary cor:hsam-module-dimension (Bir modülün büyümesi)
$M \ne 0$, sıfırlayanı $I = \{a \in A : aM = 0\}$ olan, sonlu üreteçli bir $A$-modülü olsun. O zaman $d(M) = \dim A/I$ olur.
:::

::: proof
$B = A/I$ koyun. O zaman $M$ bir $B$-modülüdür ve $\mathfrak{m}$'nin kuvvetleri ile $B$'nin maksimal idealinin kuvvetleri onun üzerinde aynı biçimde etki eder. $u_1, \dots, u_s$, $M$'yi üretsin. $B^s \to M$ örten dönüşümü $\ell(M/\mathfrak{m}^nM) \le s\,\ell(B/\mathfrak{m}^nB)$ verir, dolayısıyla $d(M) \le d(B)$ olur. $b \mapsto (bu_1, \dots, bu_s)$ ile verilen $B \to M^s$ dönüşümü birebirdir, çünkü $M$'nin tamamını yalnızca $0 \in B$ sıfırlar. @lem:hsam-additive gereğince $d(B) \le d(M^s) = d(M)$ olur. Şimdi @thm:hsam-dimension gereğince $d(B) = \dim B$'dir.
:::

::: lean cor:hsam-module-dimension
:::

## Tamlama

::: corollary cor:hsam-completion (Tamlama boyutu korur)
$\hat{A}$, $A$'nın $\mathfrak{m}$-adik tamlaması olsun. O zaman $\dim \hat{A} = \dim A$ olur ve $A$ ile $\hat{A}$'nın Hilbert-Samuel fonksiyonu aynıdır.
:::

::: proof
$\hat{A}$ halkası @thm:acmp-noetherian gereğince Noether halkasıdır. @prop:acmp-local gereğince yereldir ve maksimal ideali, $n$. kuvveti $\mathfrak{m}^n\hat{A}$ olan $\mathfrak{m}\hat{A}$'dır. @prop:acmp-complete gereğince şu olur:
$$ \hat{A}/\mathfrak{m}^n\hat{A} \cong A/\mathfrak{m}^n \qquad \text{şu değerlerin her biri için: } n \ge 1 . $$
$\hat{A}/\mathfrak{m}^n\hat{A}$'nın her $\hat{A}$-alt modülü bir $A$-alt modülüdür, tersine de öyledir, çünkü $A \to \hat{A}/\mathfrak{m}^n\hat{A}$ dönüşümü örtendir. Demek ki uzunluklar her $n$ için aynıdır ve $d(\hat{A}) = d(A)$ olur. @thm:hsam-dimension gereğince boyutlar eşittir.
:::

::: lean cor:hsam-completion
:::

Böylece $\dim k[[x_1, \dots, x_r]] = r$ ve $\dim \mathbb{Z}_p = 1$ olur. Tamlamada $y^2 = x^2(1 + x)$ düğümü, $k$ içinde $2 \ne 0$ ise iki kola ayrılır, ama boyutu $1$ olarak kalır.

## Tek bir denklem

::: proposition prop:hsam-hypersurface (Tek bir elemana bölmek)
$(A, \mathfrak{m}, k)$ bir yerel Noether halkası ve $f \in \mathfrak{m}$ olsun.

1. $\dim A - 1 \le \dim A/(f) \le \dim A$ olur.
2. Ancak ve ancak $f$, $\dim A/\mathfrak{p} = \dim A$ olan hiçbir $\mathfrak{p}$ asalının içinde değilse $\dim A/(f) = \dim A - 1$ olur.
3. $f$ sıfır bölen olmayan bir eleman ise $\dim A/(f) = \dim A - 1$ olur.
:::

::: proof
1. $A/(f)$'nin asalları, $A$'nın $f$'yi içeren asallarıdır; bu, ikinci eşitsizliği verir. Birincisi için $B = A/(f)$ ve $j = \delta(B)$ koyun. $y_1, \dots, y_j \in \mathfrak{m}$, $B$'nin bir tanım idealinin üreteçlerine gitsin. O zaman $A/(y_1, \dots, y_j, f)$ Artin halkasıdır. Demek ki $\delta(A) \le j + 1$ olur ve $A$ ve $B$ için @thm:hsam-dimension iddiayı verir.
2. Böyle bir $\mathfrak{p}$, $f$'yi içeriyorsa $\dim A/(f) \ge \dim A/\mathfrak{p} = \dim A$ olur. Tersine, $\dim A/(f) = \dim A$ olsun. $A/(f)$ içinde bu uzunlukta bir zincir, $A$'nın $f$'yi içeren bir $\mathfrak{p}$ asalından başlar ve $\dim A/\mathfrak{p} = \dim A$ olur. 1. maddeyle birlikte bu, iddiadır.
3. $\dim A/\mathfrak{p} = \dim A$ olan bir $\mathfrak{p}$ asalı minimaldir, çünkü daha küçük bir asal daha uzun bir zincir yapardı. Minimal bir asal, $A$'nın bir ilişkili asalıdır (@thm:pdec-ass-supp), dolayısıyla bütün elemanları sıfır bölendir (@thm:pdec-zero-divisors). Demek ki $f \notin \mathfrak{p}$ olur ve 2. madde uygulanır.
:::

::: lean prop:hsam-hypersurface
:::

3\. maddenin karşıtı yanlıştır. $A$, $k[x, y]/(x^2, xy)$'nin orijindeki yerel halkası olsun. Biricik minimal asalı $(x)$'tir ve $\dim A = 1$'dir. $y$ elemanı $xy = 0$ olduğundan bir sıfır bölendir, ama $(x)$ içinde değildir ve $\dim A/(y) = 0$'dır. $f \in \mathfrak{m}$ varsayımı da önemlidir. Tersinir bir $f$ için bölüm halkası, boyutu $-\infty$ olan sıfır halkasıdır.

::: check chk:hsam-dimension
1. $k[x, y, z]/(xy, xz)$'nin orijindeki yerel halkasının ve onun $x$'e, $y$'ye ve $x - y$'ye göre bölüm halkalarının boyutunu bulun.
2. $f, g \in k[x, y, z]$ orijinde sıfır olsun. $k[x, y, z]/(f, g)$'nin orijindeki yerel halkasının boyutunun en az $1$ olduğunu gösterin.
3. @eq:hsam-embedding, düğüm için $\dim A$ üzerinde hangi sınırı verir ve bu bir eşitlik midir?
:::
