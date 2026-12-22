---
title: "Çözümler"
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/solutions.md
source_hash: "1b9ee790"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:indr-opening
1. $S_3$'ün $1$, $(1\ 2)$ ve $(1\ 2\ 3)$ elemanları $S_4$'te $1$, $(1\ 2)$ ve $(1\ 2\ 3)$ elemanlarının sınıflarındadır. Demek ki $\operatorname{Res}\chi_3 = 3, 1, 0$ olur. Bu, $S_3$'ün $\{1, 2, 3\}$ üzerindeki karakteridir ve $1 + \chi$'dir.
2. Doğrusal bir karakter bir $G \to \mathbb{C}^{\times}$ homomorfizmasıdır. $H$'ye kısıtlaması bir $H \to \mathbb{C}^{\times}$ homomorfizmasıdır, dolayısıyla $H$'nin doğrusal bir karakteridir.
3. $|G| = 2|H|$ ve $\langle \chi, \chi \rangle = 1$ olduğundan
$$ \langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_H = \frac{1}{|H|}\Bigl(|G| - \sum_{g \notin H}|\chi(g)|^2\Bigr) = 2 - \frac{1}{|H|}\sum_{g \notin H}|\chi(g)|^2. $$
Bir $g \notin H$ için $\chi(g) \ne 0$ ise norm $2$'den küçüktür. Norm pozitif bir tam sayıdır, dolayısıyla $1$'dir ve @thm:chor-irreducibility gereğince $\operatorname{Res}\chi$ indirgenemezdir.
:::

::: answer chk:indr-induced
1. $(1\ 2)(3\ 4)$'ün sınıfının $3$ elemanı vardır ve hepsi $V_4$'tedir. Demek ki oradaki değer $\frac{24}{4 \cdot 3} \cdot 3 = 6$'dır. $1$'deki değer $6$'dır ve öteki sınıfların $V_4$ ile kesişimi boştur. Demek ki $\operatorname{Ind}1 = 6, 0, 6, 0, 0$ olur; bu, $1 + \operatorname{sgn} + 2\chi_2$'dir.
2. $H$ normal ve $g \notin H$ ise bütün $x$ için $x^{-1}gx \notin H$ olur. Demek ki her $\psi^{\circ}(x^{-1}gx)$ terimi $0$'dır.
3. Hayır. $\operatorname{Ind}\psi$'nin derecesi $2\psi(1)$'dir ve bu çift sayıdır.
:::

::: answer chk:indr-reciprocity
1. $\bar\lambda$'daki tek ayrıt $\chi$'ye gider, dolayısıyla $\operatorname{Ind}\bar\lambda = \chi$ olur. Sınıf formülü $1$'de $2$, $r$'de $\frac{6}{3 \cdot 2}(\omega^2 + \omega) = -1$, yansımalarda $0$ verir.
2. $\psi_1$ ve $\psi_2$ karakterler olmak üzere $\psi = \psi_1 + \psi_2$ ise $\operatorname{Ind}\psi = \operatorname{Ind}\psi_1 + \operatorname{Ind}\psi_2$ iki karakterin toplamıdır, dolayısıyla indirgenebilirdir.
3. $G$'nin bütün indirgenemez $\mu$ karakterleri doğrusaldır. Karşılıklılık gereğince $\langle \operatorname{Ind}\lambda, \mu \rangle_G = \langle \lambda, \operatorname{Res}\mu \rangle_H$ olur; bu, $\operatorname{Res}\mu = \lambda$ ise $1$, değilse $0$'dır. Demek ki $\operatorname{Ind}\lambda$, $\operatorname{Res}\mu = \lambda$ olan $\mu$'lerin toplamıdır ve $[G : H]$ olan derecesi, bunların sayısıdır.
:::

::: answer chk:indr-permutation
1. $(1\ 2)$ elemanı $\{\{1, 2\}, \{3, 4\}\}$'ü sabit bırakır ve $\{\{1, 3\}, \{2, 4\}\}$ ile $\{\{1, 4\}, \{2, 3\}\}$ çiftlerinin yerlerini değiştirir. Demek ki sabitleyenin $2$ yörüngesi vardır ve @prop:indr-rank gereğince rank $2$'dir.
2. Bir noktanın sabitleyeni aşikârdır, dolayısıyla $C_n$ üzerinde $n$ yörüngesi vardır ve rank $n$'dir. Ayrıca $\pi = n, 0, \dots, 0$ ve $\langle \pi, \pi \rangle = n^2/n = n$ olur.
3. Grup, farklı noktalardan oluşan $n(n - 1)$ sıralı ikili üzerinde geçişlidir. Yörünge-sabitleyen teoremi gereğince bir yörüngenin büyüklüğü $|G|$'yi böler.
:::

::: answer chk:indr-tables
1. $(1\ 2)(3\ 4)$'ün sınıfının $C_3$ ile kesişimi boştur. $(1\ 2\ 3)$'ün $A_4$'teki sınıfının $4$ elemanı vardır ve $C_3$ ile yalnızca $(1\ 2\ 3)$'te kesişir, dolayısıyla oradaki değer $\frac{12}{3 \cdot 4} = 1$'dir; aynısı $(1\ 3\ 2)$ için de geçerlidir. Demek ki $\operatorname{Ind}1 = 4, 0, 1, 1 = 1 + \psi$ olur.
2. $\langle i \rangle$ alt grubu değişmelidir ve indeksi $2$'dir, dolayısıyla her derece en çok $2$'dir. $8 = \sum \chi(1)^2$ ve $5$ sınıf ile dereceler $1, 1, 1, 1, 2$ olur.
3. İkisi de $1$'de $4$, $T$'nin dışında $0$'dır. Ötelemelerdeki değerler, $\zeta^{2b}$'nin $b \ne 0$ üzerinden toplamının $\frac{20}{5 \cdot 4}$ katıdır; bu toplam $\zeta^2 + \zeta^4 + \zeta + \zeta^3 = -1$'dir.
:::

::: answer chk:indr-artin-brauer
1. $E = C \times P$'de $C$ devirli çarpanı hem $C$ ile hem $P$ ile değişmelidir, dolayısıyla merkezin içindedir. $S_3$'ün merkezi aşikârdır, dolayısıyla $C = 1$ olur ve $S_3 = P$ bir $p$-grubu olurdu. Ama $|S_3| = 6$'dır.
2. $1, g, g^2, g^3$'te $\theta_{C_4} = 0, 4, 0, 4$ ve $2 - 2\lambda_2 = 2 - 2, 2 + 2, 2 - 2, 2 + 2$ olur.
3. $\operatorname{Ind}$ bir karakteri bir karaktere, yani indüklenmiş temsilin karakterine gönderir ve doğrusaldır. Demek ki karakterlerin bir farkını karakterlerin bir farkına gönderir.
:::

::: answer chk:indr-functions
1. $H = G$ için $f(x) = \sigma(x)f(1)$ olur, dolayısıyla $f$'yi $f(1)$ belirler ve her $w \in W$ böyle bir $f$ verir. Ayrıca $(g \cdot f)(1) = f(g) = \sigma(g)f(1)$'dir, dolayısıyla $f \mapsto f(1)$, $G$ ile değişmelidir.
2. $\dim F = [G : H]\dim W = 3$.
3. Sabit kalan bir $f$ için bütün $x, g$'lerde $f(xg) = f(x)$ olur, dolayısıyla $f$ sabit bir fonksiyondur ve sabit fonksiyonlar $F$'dedir. Sabit kalan fonksiyonların uzayının boyutu $1 = \langle \pi, 1 \rangle$'dir.
:::

## Alıştırmalar

::: solution exr:indr-c3-trivial
$1$'deki değer $2$'dir. $r$'de $\{r, r^2\}$ sınıfı $C_3$'ün içindedir ve değer $\frac{6}{3 \cdot 2}(1 + 1) = 2$'dir. Yansımalarda $0$'dır. Demek ki $\operatorname{Ind}1 = 2, 0, 2 = 1 + \operatorname{sgn}$ olur. @fig:indr-reciprocity içinde $1 \in \operatorname{Irr}(C_3)$'teki ayrıtlar $1$'e ve $\operatorname{sgn}$'ye gider.
:::

::: solution exr:indr-regular
$H = 1$ için $\operatorname{Ind}1(g) = \sum_{x \in G}1^{\circ}(x^{-1}gx)$ olur; bu, $g = 1$ için $|G|$, değilse $0$'dır. Bu, $\chi_{\mathrm{reg}}$'dir. Karşılıklılık gereğince $\langle \operatorname{Ind}_1^G 1, \chi \rangle_G = \langle 1, \operatorname{Res}\chi \rangle_1 = \chi(1)$ olur.
:::

::: solution exr:indr-s4-d4
$S_4$'te $r^2 = (1\ 3)(2\ 4)$ ve $(1\ 2)(3\ 4)$ çift transpozisyonlardır, $r$ bir $4$-devir, $(1\ 3)$ ise bir transpozisyondur. Demek ki kısıtlamalar şunlardır:
$$ 1 \mapsto 1, \quad \operatorname{sgn} \mapsto 1, 1, -1, -1, 1 = \lambda_3, \quad \chi_2 \mapsto 2, 2, 0, 0, 2 = 1 + \lambda_3, $$
$$ \chi_3 \mapsto 3, -1, -1, 1, -1 = \rho + \lambda_2, \qquad \chi_3' \mapsto 3, -1, 1, -1, -1 = \rho + \lambda_1. $$
Karşılıklılık aynı katlılıkları $D_4$'ün tarafından okur:
$$ \operatorname{Ind}1 = 1 + \chi_2, \quad \operatorname{Ind}\lambda_1 = \chi_3', \quad \operatorname{Ind}\lambda_2 = \chi_3, \quad \operatorname{Ind}\lambda_3 = \operatorname{sgn} + \chi_2, \quad \operatorname{Ind}\rho = \chi_3 + \chi_3'. $$
Dereceler $3, 3, 3, 3, 6$'dır; bunlar $D_4$'teki derecelerin $[S_4 : D_4] = 3$ katıdır.
:::

::: solution exr:indr-gl2-lines
$\mathbb{F}_2^2$'nin her doğrusunun sıfırdan farklı tam olarak bir vektörü vardır, dolayısıyla $3$ doğru, sıfırdan farklı $3$ vektördür. Bunların hepsini sabit bırakan bir matris bir tabanı sabit bırakır, dolayısıyla $I$'dır ve etki sadıktır. $|\mathrm{GL}_2(\mathbb{F}_2)| = (4 - 1)(4 - 2) = 6$ olduğundan etki $S_3$ üzerine bir izomorfizmadır. O zaman $\pi = 3, 1, 0$ ve $\pi - 1 = 2, 0, -1 = \chi$ olur.
:::

::: solution exr:indr-transitivity-modules
$\Phi(g \otimes (h \otimes w)) = gh \otimes w$ tanımlayın. İfade, içteki tensör çarpımında $\mathbb{C}[K]$ üzerinde, dıştakinde $\mathbb{C}[H]$ üzerinde dengelidir: $gh' \otimes (h \otimes w)$ ile $g \otimes (h'h \otimes w)$'nin ikisi de $gh'h \otimes w$'ye gider. Demek ki $\Phi$ iyi tanımlıdır ve $G$ ile değişmelidir. $\Phi'(g \otimes w) = g \otimes (1 \otimes w)$ dönüşümü de iyi tanımlıdır, çünkü $gk \otimes (1 \otimes w) = g \otimes (k \otimes w) = g \otimes (1 \otimes kw)$ olur. O zaman $\Phi\Phi' = 1$ ve $\Phi'\Phi(g \otimes (h \otimes w)) = gh \otimes (1 \otimes w) = g \otimes (h \otimes w)$ olur. Karakterler için iddia @prop:indr-transitivity ve @cor:chor-determines ile de çıkar.
:::

::: solution exr:indr-push-pull-modules
$\Phi(g \otimes (w \otimes v)) = (g \otimes w) \otimes gv$ olsun. $h \in H$ için $gh \otimes (w \otimes v)$ ile $g \otimes (hw \otimes hv)$'nin ikisi de $(gh \otimes w) \otimes ghv$'ye gider, dolayısıyla $\Phi$ iyi tanımlıdır. $G$ ile değişmelidir: $g'$ elemanı $g \otimes (w \otimes v)$'yi $g'g \otimes (w \otimes v)$'ye gönderir, $\Phi$ de bunu $(g'g \otimes w) \otimes g'gv = g'\bigl((g \otimes w) \otimes gv\bigr)$'ye gönderir. Örtendir, çünkü $(g_i \otimes w) \otimes v = \Phi(g_i \otimes (w \otimes g_i^{-1}v))$ olur. İki tarafın da boyutu $[G : H]\dim W\dim V$'dir, dolayısıyla $\Phi$ bir izomorfizmadır. Karakter biçimi @prop:indr-push-pull önermesidir.
:::

::: solution exr:indr-rank-reciprocity
$g$ elemanı $X \times Y$'nin $\pi_X(g)\pi_Y(g)$ noktasını sabit bırakır. Değerler tam sayıdır, dolayısıyla $\langle \pi_X, \pi_Y \rangle = \frac{1}{|G|}\sum_g \pi_X(g)\pi_Y(g)$ olur; Burnside lemması gereğince bu, $X \times Y$ üzerindeki yörüngelerin sayısıdır. $\pi_X = \operatorname{Ind}_H^G 1$ ile karşılıklılık $\langle 1, \operatorname{Res}\pi_Y \rangle_H$'yi, yani $H$'nin $Y$ üzerindeki yörüngelerinin sayısını verir. $S_4$'ün noktaları ve ayrıtları için $\frac{1}{24}(4 \cdot 6 + 6 \cdot 2 \cdot 2) = 2$ olur. $4$ noktasının $S_3$ sabitleyeninin ayrıtlar üzerindeki yörüngeleri “$4$'ten geçen ayrıtlar” ve “$4$'ten geçmeyen ayrıtlar”dır.
:::

::: solution exr:indr-dihedral
$srs^{-1}r^{-1} = r^{-2}$ komütatörü, normal olan $\langle r^2 \rangle$'yi üretir; $D_n/\langle r^2 \rangle$'nin mertebesi $4$'tür ve bütün kareler aşikârdır. Demek ki @prop:rgal-linear-abelianization gereğince dört doğrusal karakter $r$'yi ve $s$'yi birbirinden bağımsız olarak $\pm 1$'e gönderir. Kısım 5.5'e göre $\operatorname{Ind}\lambda_k$'nin normu ancak ve ancak $2k \not\equiv 0$ ise, yani $k \ne 0, n/2$ için $1$'dir. $1 \le k < l \le n/2 - 1$ için $k \not\equiv \pm l$ olduğundan karşılıklılık $\langle \operatorname{Ind}\lambda_k, \operatorname{Ind}\lambda_l \rangle = \langle \lambda_k, \lambda_l + \lambda_{-l} \rangle = 0$ verir. Demek ki derecesi $2$ olan bu $n/2 - 1$ karakter birbirinden farklıdır. $4 + 4(n/2 - 1) = 2n$ olduğundan @cor:chor-sum-squares gereğince liste tamdır.
:::

::: solution exr:indr-affine-p
Ötelemeler bir $T \cong C_p$ normal alt grubu oluşturur ve $F/T \cong (\mathbb{Z}/p)^{\times}$, mertebesi $p - 1$ olan devirli bir gruptur. $x \mapsto x + b$'yi $x \mapsto cx$ ile eşlemek $x \mapsto x + cb$ verir, dolayısıyla aşikâr olmayan ötelemeler tek bir sınıf oluşturur ve komütatörler $T$'yi doldurur. Demek ki $F$'nin $p - 1$ doğrusal karakteri vardır. $a \ne 1$ olan bir $x \mapsto ax + b$ dönüşümü $b/(1 - a)$'yı sabit bırakır ve $x \mapsto ax$'e eşleniktir. Merkezleyeni $\{x \mapsto a'x\}$'tir, dolayısıyla sınıfının $p$ elemanı vardır: $x \mapsto ax + b$ dönüşümleri. Bu, $1 + 1 + (p - 2) = p$ sınıf ve bir indirgenemez karakter daha verir; derecesi $d$ için $p(p - 1) = (p - 1) + d^2$, dolayısıyla $d = p - 1$ olur. $\zeta = e^{2\pi i/p}$ olmak üzere $\theta(x \mapsto x + b) = \zeta^b$ olsun. O zaman $\operatorname{Ind}_T\theta$, $1$'de $p - 1$, ötelemelerde $\frac{p(p - 1)}{p(p - 1)}\sum_{b \ne 0}\zeta^b = -1$, başka yerde $0$'dır. Normu $\frac{(p - 1)^2 + (p - 1)}{p(p - 1)} = 1$'dir.
:::

::: solution exr:indr-q8
Sınıflar $\{1\}$, $\{-1\}$, $\{\pm i\}$, $\{\pm j\}$ ve $\{\pm k\}$'dir. $Q_8/\{\pm 1\}$ bölüm grubunun mertebesi $4$'tür ve bütün kareleri aşikârdır, dolayısıyla $V_4$'tür. Dört karakteri, son üçünün çarpımı $1$ olmak üzere $1, 1, \pm 1, \pm 1, \pm 1$ verir. $\langle i \rangle$ üzerinde $\lambda(i) = i$ olsun. Sınıf formülü $\operatorname{Ind}\lambda = 2, -2, 0, 0, 0$ verir: $-1$'deki değer $\frac{8}{4 \cdot 1}\lambda(-1) = -2$, $\pm i$'deki değer $\frac{8}{4 \cdot 2}(i - i) = 0$'dır. Normu $\frac{1}{8}(4 + 4) = 1$'dir ve $4 + 4 = 8$ tabloyu tamamlar.
:::

::: solution exr:indr-compute
`examples/A8/induce/induce_test.go` içindeki `TestS5Pairs` testi bunu yapar. Noktaların her permütasyonunu $10$ çifte genişletir, $S_5$'i `Closure` ile kurar ve `PermRank` fonksiyonunu noktalar ve çiftler üzerinde çağırır. Büyüklükleri $1, 10, 20, 15, 30, 20, 24$ olan $1^5$, $2\,1^3$, $3\,1^2$, $2^2\,1$, $4\,1$, $3\,2$ ve $5$ tipindeki sınıflar üzerinde çiftler $\pi = 10, 4, 1, 2, 0, 1, 0$ verir ve
$$ \langle \pi, \pi \rangle = \tfrac{1}{120}(100 + 160 + 20 + 60 + 20) = 3. $$
$\chi_4 = 4, 2, 1, 0, 0, -1, -1$ ile $\langle \pi, \chi_4 \rangle = \frac{1}{120}(40 + 80 + 20 - 20) = 1$ olur. Demek ki $\chi_5 = \pi - 1 - \chi_4 = 5, 1, -1, 1, -1, 1, 0$'dır ve normu $\frac{1}{120}(25 + 10 + 20 + 15 + 30 + 20) = 1$'dir. Test $1$, $\chi_4$ ve $\chi_5$'in ortonormal olduğunu kontrol eder. $A_5$ için `TestA5SixPoints` testi mertebesi $5$ olan $6$ alt grubu bulur, $A_5$'i bunlar üzerinde eşleme ile etki ettirir ve rankı $2$ bulur; dolayısıyla etki @thm:indr-doubly-transitive gereğince iki kat geçişlidir.
:::

::: solution exr:indr-lean-char-tensor
```lean
import Mathlib.RepresentationTheory.Character

example {k G V W : Type*} [Field k] [Group G] [AddCommGroup V] [Module k V]
    [AddCommGroup W] [Module k W] [FiniteDimensional k V] [FiniteDimensional k W]
    (ρ : Representation k G V) (σ : Representation k G W) (g : G) :
    (ρ.tprod σ).character g = ρ.character g * σ.character g := by
  rw [Representation.char_tensor, Pi.mul_apply]
```
`Representation.char_tensor` lemması, fonksiyonların $\chi_{\rho \otimes \sigma} = \chi_\rho \cdot \chi_\sigma$ eşitliğini ifade eder. `Pi.mul_apply` iki fonksiyonun çarpımının $g$'deki değerini hesaplar.
:::

::: solution exr:indr-doubly-transitive-commutant
$P_g$, $g$'nin permütasyon matrisi olsun. O zaman $(P_gTP_g^{-1})_{gx, gy} = T_{x, y}$ olur, dolayısıyla $T$ ancak ve ancak $T_{gx, gy} = T_{x, y}$ ise bütün $P_g$'lerle değişmelidir. Böyle bir $T$, $G$'nin $X \times X$ üzerindeki her yörüngesinde sabittir. $r$ yörüngenin gösterge matrisleri bir tabandır, dolayısıyla uzayın boyutu $r$'dir. @prop:chor-hom-dim gereğince bu boyut $\dim \operatorname{End}_G(\mathbb{C}X) = \langle \pi, \pi \rangle$'dir.
:::

::: solution exr:indr-artin-span
$\varphi$, böyle bütün $A$ ve $\lambda$ için $\langle \varphi, \operatorname{Ind}_A\lambda \rangle_G = 0$ olan bir sınıf fonksiyonu olsun. Karşılıklılık gereğince $A$'nın her $\lambda$ doğrusal karakteri için $\langle \operatorname{Res}_A\varphi, \lambda \rangle_A = 0$ olur. Bu karakterler $A$'nın sınıf fonksiyonlarının bir tabanıdır (@thm:chor-basis ve @thm:rgal-abelian-degree-one), dolayısıyla $\operatorname{Res}_A\varphi = 0$ olur. Her $g$, $\langle g \rangle$ devirli alt grubundadır, dolayısıyla $\varphi(g) = 0$ olur. Gerilen uzayın ortogonal tümleyeni $0$'dır, dolayısıyla gerilen uzay bütün sınıf fonksiyonlarının uzayıdır.
:::

::: solution exr:indr-function-character
$Hg_i^{-1}$ yan kümeleri $G$'yi örtüşmeden örter, dolayısıyla $F = \bigoplus_i F_i$ olur ve $f \mapsto f(g_i^{-1})$, $F_i$'yi $W$ ile özdeşleştirir. $g \cdot f$ fonksiyonunun desteği $(\text{destek: } f)g^{-1}$ içindedir, dolayısıyla $g$, $F_i$'yi $Hg_i^{-1}g^{-1} = Hg_j^{-1}$, yani $gg_iH = g_jH$ olan $F_j$'ye götürür. İze yalnızca $g_i^{-1}gg_i \in H$ olan $F_i$'ler katkıda bulunur. Bunlar için
$$ (g \cdot f)(g_i^{-1}) = f\bigl((g_i^{-1}gg_i)g_i^{-1}\bigr) = \sigma(g_i^{-1}gg_i)f(g_i^{-1}), $$
dolayısıyla $F_i$ üzerindeki iz $\psi(g_i^{-1}gg_i)$'dir. Toplam $\sum_i \psi^{\circ}(g_i^{-1}gg_i) = \operatorname{Ind}\psi(g)$ olur.
:::

::: solution exr:indr-normal-restriction
$h \in H$ için her $x^{-1}hx$, $H$'dedir. $y \in H$ olmak üzere $x = g_iy$ yazın. O zaman
$$ \operatorname{Ind}\psi(h) = \frac{1}{|H|}\sum_i\sum_{y \in H}\psi(y^{-1}g_i^{-1}hg_iy) = \sum_i \psi(g_i^{-1}hg_i) = \sum_i \psi^{g_i}(h). $$
Her $\psi^g$, $H$'nin, normu $\psi$'ninki olan indirgenemez bir karakteridir ve $y \in H$ için $\psi^{gy} = \psi^g$ olur. Demek ki karşılıklılık gereğince $\langle \operatorname{Ind}\psi, \operatorname{Ind}\psi \rangle = \langle \psi, \sum_i \psi^{g_i} \rangle$, $\psi^g = \psi$ olan $gH$ yan kümelerinin sayısıdır. Bu, ancak ve ancak bütün $g \notin H$ için $\psi^g \ne \psi$ ise $1$'dir. $D_n$'de $\lambda_k^s = \lambda_{-k}$'dir ve bu, $\lambda_k$'den ancak ve ancak $2k \not\equiv 0$ ise farklıdır. $F_{20}$'de $x \mapsto ax$ ile eşleme $\theta$'yı $b \mapsto \zeta^{b/a}$'ya gönderir; $a \ne 1$ için bu, $\theta$'dan farklıdır.
:::

::: solution exr:indr-brauer-reduction
1. $V$ toplama altında ve negatif alma altında kapalıdır. $\chi \in R(G)$ için @prop:indr-push-pull, $\chi \cdot \operatorname{Ind}_E\varphi = \operatorname{Ind}_E(\varphi \cdot \operatorname{Res}\chi)$ verir ve $\varphi \cdot \operatorname{Res}\chi \in R(E)$ olur.
2. Devirli bir $A$ grubu her $p$ asalı için elemanterdir: Sylow $p$-alt grubu ile mertebesi $p$ ile aralarında asal olan devirli bir grubun çarpımıdır. @thm:indr-artin teoreminin ispatı, $\theta_A \in R(A)$ olmak üzere $|G| \cdot 1 = \sum_A \operatorname{Ind}_A\theta_A$ yazar.
3. Hiçbir $p$ asalı $|G|$'nin ve $m_p$'lerin hepsini birden bölmez, çünkü $p$, $|G|$'yi bölüyorsa $p \nmid m_p$ olur. Demek ki $a|G| + \sum_p b_pm_p = 1$ olan $a$ ve $b_p$ tam sayıları vardır ve $1 = a|G| \cdot 1 + \sum_p b_pm_p \cdot 1 \in V$ olur. $1$'i içeren bir ideal $R(G)$'dir.
4. Her $\varphi \in R(E)$, $E$'nin indirgenemez karakterlerinin tam sayı katsayılı bir bileşimidir ve bunların her biri $\operatorname{Ind}_{E'}^E\lambda$ biçimindedir. Elemanter bir grubun bir $E'$ alt grubu elemanterdir. @prop:indr-transitivity gereğince $\operatorname{Ind}_E^G\operatorname{Ind}_{E'}^E\lambda = \operatorname{Ind}_{E'}^G\lambda$ olur. Demek ki $G$'nin her karakteri, @thm:indr-brauer teoremindeki gibi tam sayı katsayılı bir bileşimdir. Brauer'in ispatının zor yanı, $m_p$'lerin varlığıdır [@serre1977, Bölüm 10].
:::

::: solution exr:indr-frobenius-1898
1. $\chi \in \operatorname{Irr}(G)$ için $\langle \operatorname{Ind}\psi, \chi \rangle = \langle \psi, \operatorname{Res}\chi \rangle_H$ en az $0$ olan bir tam sayıdır, çünkü ikisi de $H$'nin karakterleridir (@cor:chor-multiplicity). @thm:chor-basis gereğince $\operatorname{Ind}\psi = \sum_\chi \langle \operatorname{Ind}\psi, \chi \rangle\chi$ olur ve bu, derecesi $[G : H]\psi(1) > 0$ olan bir karakterdir.
2. $\langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_H = \frac{1}{|H|}\bigl(|G| - \sum_{g \notin H}|\chi(g)|^2\bigr) = [G : H] - \frac{1}{|H|}\sum_{g \notin H}|\chi(g)|^2$. Eşitlik ancak ve ancak bütün $g \notin H$ için $\chi(g) = 0$ ise geçerlidir.
3. $\chi_2 = 2, 0, 2, -1, 0$, tek permütasyonlarda $0$'dır. $\lambda + \bar\lambda$ kısıtlamasının normu $2 = [S_4 : A_4]$'tür.
:::
