---
title: "Çözümler"
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/solutions.md
source_hash: "cf9a2c30"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:chor-opening
1. $1$, $r^2$, $\{r, r^3\}$, $\{s, sr^2\}$ ve $\{sr, sr^3\}$ sınıfları üzerinde $2, -2, 0, 0, 0$'dır. Dik açılı bir dönmenin ve her yansımanın izi $0$'dır.
2. @prop:chor-basic önermesinin 4. maddesi gereğince $3c = -3$ olmak üzere $\rho(g) = cI$'dır. Demek ki $\rho(g) = -I$ olur.
3. Hayır. Her $g \in S_3$, $g^{-1}$ ile eşleniktir, bu yüzden $\chi(g)$ gerçektir. Özdeğerleri $1$'in küpkökleri ya da $1$'in karekökleridir. Küpköklerin gerçek olan bir $a + b\omega + c\bar\omega$ toplamında $b = c$'dir, dolayısıyla toplam $a - b$'ye eşittir. İki durumda da $\chi(g)$ bir tam sayıdır.
:::

::: answer chk:chor-constructions
1. @prop:chor-constructions gereğince $\chi\overline{\chi} = |\chi|^2$'dir, yani $4, 0, 1$'dir.
2. $\operatorname{sgn}^2 = 1$, aşikâr karakter.
3. $\dim \Lambda^2 V = n(n-1)/2$'dir ve bu ancak ve ancak $n \le 1$ ise $0$'dır.
:::

::: answer chk:chor-orthogonality
1. $Q_8$'in sınıfları $\{1\}$, $\{-1\}$, $\{\pm i\}$, $\{\pm j\}$ ve $\{\pm k\}$'dir ve $\chi = 2, -2, 0, 0, 0$'dır. Demek ki $\langle \chi, \chi \rangle = \frac{1}{8}(4 + 4) = 1$ olur.
2. $3 = \sum a_i^2$, üç $a_i$'nin $1$'e eşit olmasını zorunlu kılar. Demek ki $V$, hiçbir ikisi denk olmayan üç indirgenemez temsilin toplamıdır.
3. $1$, $\operatorname{sgn}$ ve düzlemle iç çarpımları $0$, $0$ ve $\frac{1}{6}(8 + 0 + 2 \cdot 2) = 2$'dir. Demek ki temsil, düzlemin iki kopyasının toplamıdır.
:::

::: answer chk:chor-decompose
1. Karakter $3, 1, 3, 0, 1$'dir. Tabloyla iç çarpımları $1, 0, 1, 0, 0$'dır, dolayısıyla $1 + \chi_2$'dir.
2. @thm:chor-irreducibility ve ispatı gereğince, $a_i$ tam sayılarıyla $\langle \chi, \chi \rangle = \sum a_i^2$'dir.
3. @cor:chor-regular gereğince $|G| = 1 + 1 + 1 + 9 = 12$'dir. $A_4$ grubu bir örnektir.
:::

::: answer chk:chor-basis
1. $D_4$'ün $5$ sınıfı, dolayısıyla $5$ indirgenemez karakteri vardır. Dört kare ile bir kare daha, $8$'i yalnızca $1 + 1 + 1 + 1 + 4$ olarak verir; bu yüzden dereceler $1, 1, 1, 1, 2$'dir.
2. $\varphi = 0$, çünkü $\operatorname{Irr}(G)$ bir tabandır ve $\varphi$'nin katsayıları bu iç çarpımlardır.
3. $\hat{f}(\rho) = \rho(1) = I$'dır. $g = 1$'de formül $1 = \frac{1}{|G|}\sum_\rho d_\rho^2$ der; bu yine @cor:chor-regular sonucudur.
:::

::: answer chk:chor-centre
1. $\zeta = e^{2\pi i/n}$ olmak üzere $\chi(g^j) = \zeta^{kj}$ ve $\psi(g^j) = \zeta^{lj}$ olsun. O zaman $e_\chi = \frac{1}{n}\sum_j \zeta^{-kj}g^j$'dir ve $\psi$ üzerinde $\frac{1}{n}\sum_j \zeta^{(l-k)j}$ olarak etki eder; bu, $l = k$ ise $1$, değilse $0$'dır.
2. $\chi_3(1)^2 = 9$.
3. $\omega_{\chi_2}(z_C) = 6 \cdot 0/2 = 0$.
:::

::: answer chk:chor-virtual
1. Fark $1, -1, -2$'dir. $1$ ile iç çarpımı $\frac{1}{6}(1 - 3 - 4) = -1 < 0$'dır, bu yüzden bir karakter değildir.
2. $\theta = \sum a_\chi\chi$ ve $\psi = \sum b_\chi\chi$ ile $\langle \theta, \psi \rangle = \sum a_\chi b_\chi \in \mathbb{Z}$ olur.
3. $\chi_3^2 = 9, 1, 1, 0, 1$'in tabloyla iç çarpımları $1, 0, 1, 1, 1$'dir. Demek ki $\chi_3^2 = 1 + \chi_2 + \chi_3 + \chi_3'$ ve $9 = 1 + 2 + 3 + 3$ olur.
:::

## Alıştırmalar

::: solution exr:chor-regular-character
1. $g$'nin matrisinde $gx$ satırı ile $x$ sütununda $1$ vardır. Bir köşegen elemanı ancak ve ancak $gx = x$, yani $g = 1$ ise $1$'dir. Demek ki iz $1$'de $|G|$, başka her yerde $0$'dır.
2. $\langle \chi_{\mathrm{reg}}, \chi \rangle = \frac{1}{6} \cdot 6\chi(1) = \chi(1)$'dir, yani $1, 1, 2$'dir. Demek ki $\chi_{\mathrm{reg}} = 1 + \operatorname{sgn} + 2\chi$ olur. Bu, $1$'de $1 + 1 + 4 = 6$, bir yansımada $1 - 1 + 0 = 0$, bir dönmede $1 + 1 - 2 = 0$'dır.
3. $\langle \chi_{\mathrm{reg}}, \chi_{\mathrm{reg}} \rangle = \frac{1}{|G|}|G|^2 = |G|$. Bu, $\sum_\chi \chi(1)^2 = |G|$ ile uyuşur.
:::

::: solution exr:chor-s3-permutation
Büyüklükleri $1, 3, 2$ olan sınıflar üzerinde $\pi = 3, 1, 0$'dır. Demek ki $\langle \pi, \pi \rangle = \frac{1}{6}(9 + 3) = 2$ ve $\langle \pi, 1 \rangle = \frac{1}{6}(3 + 3) = 1$ olur. @thm:chor-irreducibility ve ispatı gereğince $\pi$, iki farklı indirgenemez karakterin toplamıdır ve bunlardan biri $1$'dir. Demek ki $\pi - 1 = 2, 0, -1$ indirgenemezdir ve düzlemin karakteridir.
:::

::: solution exr:chor-s4-exterior
1. Özdeğerler sırasıyla $1, 1, 1$; $-1, 1, 1$; $-1, -1, 1$; $\omega, \bar\omega, 1$; ve $i, -1, -i$'dir. İkililerin çarpımlarının toplamları $3$, $-1 - 1 + 1 = -1$, $1 - 1 - 1 = -1$, $1 + \omega + \bar\omega = 0$ ve $-i + 1 + i = 1$ olur.
2. $\chi^2 = 9, 1, 1, 0, 1$ ve $\chi(g^2) = 3, 3, 3, 0, -1$'dir, dolayısıyla $\frac{1}{2}(\chi^2 - \chi(g^2)) = 3, -1, -1, 0, 1$ olur.
3. Normu $\frac{1}{24}(9 + 6 + 3 + 0 + 6) = 1$'dir, bu yüzden @thm:chor-irreducibility gereğince $\Lambda^2 V$ indirgenemezdir. Değerleri $\chi_3' = \operatorname{sgn} \cdot \chi_3$ karakterininkilerdir.
:::

::: solution exr:chor-c4-table
1. $\langle \chi_k, \chi_l \rangle = \frac{1}{4}\sum_{j=0}^{3}i^{(k-l)j}$'dir. $k = l$ ise bu $1$'dir. Değilse $w = i^{k-l} \ne 1$ için $w^4 = 1$'dir ve $1 + w + w^2 + w^3 = (w^4 - 1)/(w - 1) = 0$ olur.
2. $J$ dik açılı dönme olmak üzere $I$, $J$, $-I$, $-J$ matrislerinin izleri $2, 0, -2, 0$'dır. $\chi_k$ ile iç çarpım $\frac{1}{4}(2 - 2(-1)^k)$'dir; bu, $k = 1, 3$ için $1$, $k = 0, 2$ için $0$'dır. Demek ki karakter $\chi_1 + \chi_3$'tür ve $J$'nin özdeğerleri $i$ ve $-i$'dir.
:::

::: solution exr:chor-basic-proof
1. $\langle u, v \rangle_G$ Hermitsel iç çarpımların bir toplamıdır, bu yüzden doğrusal ve eşlenik simetriktir; $v \ne 0$ için de $g = 1$ teriminden $\langle v, v \rangle_G \ge (v, v) > 0$ olur. Ayrıca $gh$, $G$'yi taradığından $\langle \rho(h)u, \rho(h)v \rangle_G = \sum_g (\rho(gh)u, \rho(gh)v) = \langle u, v \rangle_G$ olur.
2. Ortonormal bir tabanda, iç çarpımı koruyan bir matrisin sütunları ortonormaldir, bu yüzden matris üniterdir.
3. Üniter bir matris normaldir, bu yüzden A2, @thm:spec-complex gereğince ortonormal bir tabanda köşegenleştirilebilir. $\rho(g)v = \lambda v$ olan bir $v$ özvektörü $\langle v, v \rangle_G = |\lambda|^2\langle v, v \rangle_G$ verir, dolayısıyla $|\lambda| = 1$'dir. O zaman $\rho(g^{-1}) = \rho(g)^{-1}$, $\rho(g)$'nin eşlenik devriğidir, bu yüzden izi $\overline{\chi(g)}$'dir.
:::

::: solution exr:chor-sym-alt-proof
1. $T(e_i \otimes e_j) = e_j \otimes e_i$'dir, dolayısıyla $(A \otimes A)T(e_i \otimes e_j) = Ae_j \otimes Ae_i = \sum_{k, l}a_{kj}a_{li}\,e_k \otimes e_l$ olur. $e_i \otimes e_j$'nin katsayısı $a_{ij}a_{ji}$'dir ve $\sum_{i,j}a_{ij}a_{ji} = \operatorname{tr}(A^2)$ olur.
2. $T^2 = 1$'dir, dolayısıyla $P = \frac{1}{2}(1 + T)$ için $P^2 = P$ olur. $P$, $\mathrm{Sym}$'i sabit bırakır ve $\mathrm{Alt}$'ı sıfırlar. Ayrıca $T(A \otimes A) = (A \otimes A)T$'dir, çünkü ikisi de $u \otimes v$'yi $Av \otimes Au$'ya gönderir.
3. $A \otimes A$, $\mathrm{Sym}$ ve $\mathrm{Alt}$'ı kendi içlerine götürür. $\mathrm{Sym} \oplus \mathrm{Alt}$ toplamına uyan bir tabanda $(A \otimes A)P$, $\mathrm{Sym}$'in bloğunu korur, öteki blok yerine $0$ koyar. Demek ki @prop:chor-constructions ve 1. madde ile $\mathrm{Sym}$ üzerindeki iz $\operatorname{tr}((A \otimes A)P) = \frac{1}{2}(\operatorname{tr}(A)^2 + \operatorname{tr}(A^2))$ olur. $\mathrm{Alt}$ üzerindeki iz geri kalandır: $\frac{1}{2}(\operatorname{tr}(A)^2 - \operatorname{tr}(A^2))$. $A = \rho(g)$ ve $A^2 = \rho(g^2)$ ile bu, @prop:chor-sym-alt önermesidir.
:::

::: solution exr:chor-kernel
1. $\rho(g) = I$ ise $\chi(g) = \chi(1)$'dir. Tersine, $\chi(g) = \chi(1)$ eşitliği $|\chi(g)| = \chi(1)$ verir, dolayısıyla @prop:chor-basic gereğince $\rho(g) = cI$ olur ve $nc = n$, $c = 1$ verir.
2. $\ker\rho$, $\rho(g) = I$ olan $g$'lerin kümesidir ve 1. madde bunu $\chi$ ile betimler.
3. $1$ için çekirdek $S_4$, $\operatorname{sgn}$ için $A_4$'tür. $\chi_2$ için $2$ değeri $1$'de ve $(1\ 2)(3\ 4)$'ün sınıfında görülür, bu yüzden çekirdek $V_4 = \{1, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$'tür. $\chi_3$ ve $\chi_3'$ için $3$ değeri yalnızca $1$'de görülür, bu yüzden bu temsiller sadıktır.
:::

::: solution exr:chor-sum-squares-proof
1. $\mathcal{C}(G)$'nin bir tabanının $\dim \mathcal{C}(G) = r$ elemanı vardır; $r$ sınıf sayısıdır. Demek ki $|\operatorname{Irr}(G)| = r$'dir. Taban ortonormal olduğundan $\chi_{\mathrm{reg}}$ sınıf fonksiyonu $\sum_\chi \langle \chi_{\mathrm{reg}}, \chi \rangle\chi = \sum_\chi \chi(1)\chi$ olur. $1$'de bu $|G| = \sum_\chi \chi(1)^2$ verir.
2. İkisinin de $5$ indirgenemez karakteri vardır, bunlardan biri aşikârdır ve derecelerin karelerinin toplamı $8$'dir. Toplamı $7$ olan dört kare $1, 1, 1, 4$'tür. Demek ki iki grubun da dereceleri $1, 1, 1, 1, 2$'dir ve dereceler onları birbirinden ayırt etmez.
:::

::: solution exr:chor-dihedral-count
1. $sr^ks^{-1} = r^{-k}$'den, dönmeler $\{1\}$, $0 < k < n/2$ için $\{r^k, r^{-k}\}$ ve $n$ çift sayı ise $\{r^{n/2}\}$ sınıflarına ayrılır. Ayrıca $r^j(sr^k)r^{-j} = sr^{k-2j}$ ve $s(sr^k)s^{-1} = sr^{-k}$'dir. Demek ki $sr^k$ yansımaları, $n$ tek sayı ise bir sınıf, $n$ çift sayı ise $k$'nin paritesine göre iki sınıf oluşturur. Bu, $n$ tek sayı ise $1 + \frac{n-1}{2} + 1 = \frac{n+3}{2}$ sınıf verir. $n$ çift sayı ise $1 + \frac{n-2}{2} + 1 + 2 = \frac{n+6}{2}$ verir.
2. $\rho_k$'nin izi $r^j$'de $2\cos(2\pi kj/n)$, her yansımada $0$'dır. $n$, $2k$'yi bölmediğinden normu $\frac{1}{2n}\sum_j 4\cos^2(2\pi kj/n) = \frac{1}{n}\sum_j (1 + \cos(4\pi kj/n)) = 1$ olur. $0 < k < n/2$ için $r$'deki $2\cos(2\pi k/n)$ değerleri farklıdır, bu yüzden karakterler farklıdır.
3. $n$ tek sayı ise $\frac{n-1}{2}$ tane $\rho_k$ karakteri vardır; demek ki $2$ karakter daha vardır ve bunların derecelerinin karelerinin toplamı $2n - 4 \cdot \frac{n-1}{2} = 2$'dir. Demek ki doğrusaldırlar. $n$ çift sayı ise $\frac{n-2}{2}$ tane $\rho_k$ karakteri ve derecelerinin karelerinin toplamı $2n - 2(n-2) = 4$ olan $4$ karakter daha vardır; demek ki dört doğrusal karakter vardır.
:::

::: solution exr:chor-s3-class-sums
1. $z_2^2$, yansımaların $9$ tane $st$ çarpımının toplamıdır. $s = t$ olan $3$ çarpım $1$'dir. Öteki $6$ çarpım dönmedir ve $r, r^2$'nin her biri $3$ kez görülür. Demek ki $z_2^2 = 3z_1 + 3z_3$ olur. $6$ tane $sr^k$ çarpımı yansımadır, her yansıma iki kez görülür, dolayısıyla $z_2z_3 = 2z_2$ olur. $z_3^2 = r^2 + 2r^3 + r^4 = 2 + r + r^2$'dir.
2. $(\omega(z_1), \omega(z_2), \omega(z_3))$ üçlüsü sırasıyla $(1, 3, 2)$, $(1, -3, 2)$ ve $(1, 0, -1)$ olmak üzere, üç çarpım birincisi için $9 = 3 + 6$, $6 = 6$ ve $4 = 2 + 2$ verir. İkincisi için $9 = 3 + 6$, $-6 = -6$ ve $4 = 2 + 2$, üçüncüsü için $0 = 3 - 3$, $0 = 0$ ve $1 = 2 - 1$ verir.
3. $e_1 = \frac{1}{6}(z_1 + z_2 + z_3)$, $e_{\operatorname{sgn}} = \frac{1}{6}(z_1 - z_2 + z_3)$ ve $e_\chi = \frac{1}{3}(2z_1 - z_3)$'tür. O zaman $e_\chi^2 = \frac{1}{9}(4z_1 - 4z_3 + 2z_1 + z_3) = \frac{1}{3}(2z_1 - z_3)$ olur.
:::

::: solution exr:chor-cube-compute
Bunu `examples/A8/characters/characters_test.go` dosyasındaki `TestCube` testi yapar. Test $26$ vektörü listeler, iki dönüşü bunların permütasyonları olarak yazar ve $24$ dönmeyi `Closure` ile kurar. Vektörleri sıfır elemanlarının sayısına göre yüzlere, ayrıtlara ve köşelere ayırır ve her köşegeni, birinci koordinatı $1$ olan köşesiyle adlandırır. Köşegenler üzerindeki etki, $S_4$'teki sınıfı ve Kısım 3.4'ün tablosunu verir. `PermChar` sabit noktaları sayar. $1$'in, ayrıt eksenleri etrafındaki yarım dönüşlerin, yüz eksenleri etrafındaki yarım dönüşlerin, üçte birlik dönüşlerin ve çeyrek dönüşlerin sınıfları üzerinde:

| küme | karakter | ayrışım |
|---|---|---|
| yüzler | $6, 0, 2, 0, 2$ | $1 + \chi_2 + \chi_3'$ |
| ayrıtlar | $12, 2, 0, 0, 0$ | $1 + \chi_2 + 2\chi_3 + \chi_3'$ |
| köşeler | $8, 0, 0, 2, 0$ | $1 + \operatorname{sgn} + \chi_3 + \chi_3'$ |

Dönmeler her küme üzerinde geçişli etki ettiğinden, aşikâr karakterin katlılığı her birinde $1$'dir. Derecelerin toplamları tutar: $6 = 1 + 2 + 3$, $12 = 1 + 2 + 6 + 3$ ve $8 = 1 + 1 + 3 + 3$.
:::

::: solution exr:chor-lean-char-one
```lean
import Mathlib

example {k G V : Type*} [Field k] [Group G] [AddCommGroup V] [Module k V]
    [FiniteDimensional k V] (ρ : Representation k G V) :
    ρ.character 1 = Module.finrank k V :=
  ρ.char_one
```
İfade, `Representation.char_one` lemmasının kendisidir. Elle yapmak için `rw [Representation.character, map_one, LinearMap.trace_one]` karakteri $\rho(1)$'in izine açar, $\rho(1)$ yerine birim dönüşümü koyar ve birim dönüşümün izinin boyut olmasını kullanır.
:::

::: solution exr:chor-orthogonality-proof
1. $\rho_U(h)p = \frac{1}{|G|}\sum_g \rho_U(hg) = p$'dir, dolayısıyla $p$, $U$'yu $U^G$'nin içine götürür. $u \in U^G$ için $pu = \frac{1}{|G|}\sum_g u = u$ olur. Demek ki $p^2 = p$'dir ve $p$, görüntüsü $U^G$ olan bir izdüşümdür. Bir izdüşümün izi, görüntüsünün boyutudur, dolayısıyla $\dim U^G = \operatorname{tr}p = \frac{1}{|G|}\sum_g \chi_U(g)$ olur.
2. @thm:rgal-hom-invariants gereğince $\operatorname{Hom}_G(V, W) = \operatorname{Hom}(V, W)^G$'dir ve @prop:chor-constructions gereğince $\operatorname{Hom}(V, W)$'nin karakteri $\overline{\chi_V}\chi_W$'dir. 1\. madde $\frac{1}{|G|}\sum_g \chi_W(g)\overline{\chi_V(g)} = \langle \chi_W, \chi_V \rangle$ verir.
3. $V$ ve $W$ indirgenemez ise ve denk değilse A6, @thm:ssm-schur gereğince $\operatorname{Hom}_G(V, W) = 0$'dır. $f: V \to W$ bir denklik ise $\phi \mapsto f \circ \phi$, $\operatorname{End}_G(V)$'yi $\operatorname{Hom}_G(V, W)$ üzerine götürür ve A6, @prop:ssm-schur-closed gereğince $\operatorname{End}_G(V) = \mathbb{C}$'dir. Demek ki boyut $1$'dir. Sonuç olarak $\langle \chi_W, \chi_V \rangle$ iki durumda sırasıyla $0$ ve $1$'dir; bu, @thm:chor-orthogonality teoremidir.
:::

::: solution exr:chor-idempotents-proof
1. $\rho$ ve $\sigma$'nın karakterleri $\chi$ ve $\psi$, $\rho$'nun derecesi $n$ olsun. O zaman $\chi(h)\psi(h^{-1}g) = \sum_{i, j, k}\rho(h)_{ii}\,\sigma(h^{-1})_{jk}\,\sigma(g)_{kj}$ olur. $\psi \ne \chi$ ise, ispattaki $\frac{1}{|G|}\sum_h \rho(h)_{ii}\sigma(h^{-1})_{jk} = 0$ bağıntısı, $\rho$ ile $\sigma$'nın rolleri yer değiştirmiş olarak, ortalamayı $0$ yapar. $\psi = \chi$ ise $\sigma = \rho$ alın. O zaman $\frac{1}{|G|}\sum_h \rho(h)_{ii}\rho(h^{-1})_{jk} = \delta_{ij}\delta_{ik}/n$'dir ve ortalama $\sum_i \rho(g)_{ii}/n = \chi(g)/\chi(1)$ olur.
2. $e_\chi e_\psi$'de $g$'nin katsayısı $h \cdot h^{-1}g$ ikililerinden gelir:
$$ \frac{\chi(1)\psi(1)}{|G|^2}\sum_h \overline{\chi(h)}\,\overline{\psi(h^{-1}g)}. $$
1\. madde gereğince bu, $\psi \ne \chi$ için $0$, $\psi = \chi$ için $\frac{\chi(1)^2}{|G|} \cdot \frac{\overline{\chi(g)}}{\chi(1)} = \frac{\chi(1)}{|G|}\overline{\chi(g)}$, yani $g$'nin $e_\chi$'deki katsayısıdır.
3. @cor:chor-regular gereğince $\sum_\chi e_\chi$'de $g$'nin katsayısı $\frac{1}{|G|}\sum_\chi \chi(1)\overline{\chi(g)} = \frac{1}{|G|}\overline{\chi_{\mathrm{reg}}(g)}$'dir. Bu, $g = 1$'de $1$, başka her yerde $0$'dır, dolayısıyla toplam $1$'dir.
4. $e_\chi$'nin katsayıları sınıflar üzerinde sabittir, bu yüzden $e_\chi$ merkezîdir.
:::

::: solution exr:chor-fourier-proof
1. $f$ bir sınıf fonksiyonu olduğundan $\rho(h)\hat{f}(\rho)\rho(h)^{-1} = \sum_g f(g)\rho(hgh^{-1}) = \hat{f}(\rho)$ olur. A6, @prop:ssm-schur-closed gereğince $\hat{f}(\rho) = cI$'dır ve $\chi(1)c = \sum_g f(g)\chi(g) = |G|\langle f, \overline{\chi} \rangle$ olur.
2. Ters çevirme formülü $f(g) = \frac{1}{|G|}\sum_\rho \chi_\rho(1)c_\rho\chi_\rho(g^{-1}) = \sum_\rho \langle f, \overline{\chi_\rho} \rangle\overline{\chi_\rho}(g)$ verir. $\overline{\chi_\rho}$ fonksiyonu dualin karakteridir; dual, normu $1$ olduğundan indirgenemezdir. Dualin duali yine $\rho$'dur, dolayısıyla $\rho \mapsto \rho^{*}$ denklik sınıflarını permüte eder ve toplam $\sum_\chi \langle f, \chi \rangle\chi$ olur.
3. $f$, yansımaların gösterge fonksiyonu ise $\sum_g |f(g)|^2 = 3$'tür. 1\. madde gereğince $\hat{f}(1) = 3$, $\hat{f}(\operatorname{sgn}) = -3$ ve $\chi$ yansımalarda $0$ olduğundan $\hat{f}(\chi) = 0$'dır. Her yansıma kendi tersidir ve $f$ gerçek değerlidir, dolayısıyla $f^{*} = f$'dir. Sağ taraf $\frac{1}{6}(9 + 9 + 2 \cdot 0) = 3$ olur.
:::

::: solution exr:chor-virtual-proof
1. $\theta \in R(G)$ ise $\langle \theta, \chi \rangle$ katsayıları tam sayılardır. Tersine, @thm:chor-basis gereğince $\theta = \sum_\chi \langle \theta, \chi \rangle\chi$'dir, dolayısıyla iç çarpımların tam sayı olması $\theta$'yı $R(G)$ içine koyar.
2. $a_\chi$ tam sayılarıyla $\sum_\chi a_\chi^2 = 2$ olması, bunlardan tam olarak ikisinin $\pm 1$, ötekilerin $0$ olmasını zorunlu kılar.
3. $\chi_3^2 = 9, 1, 1, 0, 1$'dir. $\theta = 3, -1, -1, 0, 1$'i elde etmek için sınıf sınıf $1$'i, $\chi_2 = 2, 0, 2, -1, 0$'ı ve $\chi_3 = 3, 1, -1, 0, -1$'i çıkarın. $\theta$, $R(S_4)$ içindedir, normu $\frac{1}{24}(9 + 6 + 3 + 0 + 6) = 1$'dir ve $\theta(1) = 3 > 0$'dır. Demek ki @prop:chor-virtual-irreducible gereğince indirgenemezdir. Bu, $\chi_3'$ karakteridir.
:::

::: solution exr:chor-group-determinant
1. $\rho_{\mathrm{reg}}(k)$'de $kh$ satırı ile $h$ sütununda $1$ vardır. Demek ki $\sum_k x_k\rho_{\mathrm{reg}}(k)$'nin $(g, h)$ elemanı, $kh = g$ olmak üzere $x_k$, yani $x_{gh^{-1}}$'dir.
2. @cor:chor-regular ve @cor:chor-determines gereğince $\rho_{\mathrm{reg}}$, her $\rho$'nun $d_\rho$ kopyasının direkt toplamına denktir. Demek ki öyle bir $P$ vardır ki her $k$ için $P^{-1}\rho_{\mathrm{reg}}(k)P$, blokları $\rho(k)$ olan blok köşegen bir matristir. O zaman $P^{-1}(\sum_k x_k\rho_{\mathrm{reg}}(k))P$, blokları $\sum_k x_k\rho(k)$ olan blok köşegen matristir ve determinant, blokların determinantlarının çarpımıdır.
3. Değişmeli $G$ için her $\rho$, $d_\rho = 1$ olan bir $\lambda$ doğrusal karakteridir (@thm:rgal-abelian-degree-one) ve $\det(\sum_g x_g\lambda(g)) = \sum_g \lambda(g)x_g$ olur.
4. Düzlem için $\Phi = \det(\sum_g x_g\rho(g))$, derecesi $2$ olan bir form olmak üzere $\Theta(S_3) = (\sum_g x_g)(\sum_g \operatorname{sgn}(g)x_g)\Phi^2$'dir. Derecelerin toplamı $1 + 1 + 4 = 6$'dır. Yansımalarda $x_g = 0$ ise $\Phi = \det(x_1I + x_r\rho(r) + x_{r^2}\rho(r)^2)$ olur. $\rho(r)$'nin, özdeğerleri $\omega$ ve $\omega^2$ olan özvektörlerinden oluşan bir tabanda matris köşegendir ve $\Phi = (x_1 + \omega x_r + \omega^2 x_{r^2})(x_1 + \omega^2 x_r + \omega x_{r^2})$ olur.
:::

::: solution exr:chor-basis-fourier
1. $\overline{\varphi}$ sınıflar üzerinde sabit olduğundan $\rho(h)\rho_\varphi\rho(h)^{-1} = \sum_g \overline{\varphi(g)}\rho(hgh^{-1}) = \rho_\varphi$ olur. A6, @prop:ssm-schur-closed gereğince $\rho_\varphi = \lambda I$'dır ve $n\lambda = \sum_g \overline{\varphi(g)}\chi(g) = |G|\langle \chi, \varphi \rangle$ olur.
2. 1\. madde gereğince her indirgenemez $\rho$ için $\rho_\varphi = 0$'dır. Maschke teoremi (Bölüm 2) gereğince her $\sigma$ temsili indirgenemez temsillerin bir direkt toplamına denktir ve $\sigma_\varphi$, karşılık gelen $\rho_\varphi$'lerin toplamıdır, yani $0$'dır.
3. Düzenli temsil için $0 = \sum_g \overline{\varphi(g)}\,g \cdot 1 = \sum_g \overline{\varphi(g)}\,g$ olur. $g$ elemanları $\mathbb{C}[G]$'nin bir tabanıdır, dolayısıyla $\varphi = 0$'dır. Demek ki $\operatorname{Irr}(G)$'nin gerdiği uzayın $\mathcal{C}(G)$'deki ortogonal tümleyeni $0$'dır ve $\operatorname{Irr}(G)$, $\mathcal{C}(G)$'yi gerer. @thm:chor-orthogonality ile birlikte bu bir ortonormal tabandır ve A6, Bölüm 11 hiç kullanılmadan sınıf sayısı $|\operatorname{Irr}(G)|$'dir.
:::
