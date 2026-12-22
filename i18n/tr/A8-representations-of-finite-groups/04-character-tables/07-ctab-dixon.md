---
title: "Tabloyu hesaplama"
source: content/A8-representations-of-finite-groups/04-character-tables/07-ctab-dixon.md
source_hash: "83ada854"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Burnside'ın yöntemi

Sınıf sabitleri tabloyu doğrusal cebirle geri verir. Her $C_i$ sınıfı için $M_i$, elemanları $(M_i)_{jk} = a_{ijk}$ olan $r \times r$ matris olsun. $\chi \in \operatorname{Irr}(G)$ için $w^\chi$, bileşenleri $w^\chi_k = \omega_\chi(z_k) = |C_k|\chi(g_k)/\chi(1)$ olan vektör olsun; dolayısıyla $w^\chi_1 = 1$'dir.

1. $M_i$ matrisleri birbiriyle değişmelidir. $M_i$'nin devriği, $\mathbb{C}[G]$'nin merkezi üzerindeki $u \mapsto z_iu$ dönüşümünün $z_1, \dots, z_r$ tabanındaki matrisidir. $z_i$'ler değişmeli olduğundan bu dönüşümler de değişmelidir.
2. Her $w^\chi$, her $M_i$'nin $w^\chi_i$ özdeğerli bir özvektörüdür. $z_iz_j = \sum_k a_{ijk}z_k$ eşitliğine $\omega_\chi$'yi uygulayın. Bu, $w^\chi_iw^\chi_j = \sum_k a_{ijk}w^\chi_k = (M_iw^\chi)_j$ verir.
3. $w^\chi$ vektörleri doğrusal bağımsızdır. Satırları $w^\chi$ olan matris $D_1^{-1}XD$'dir; burada $X$ tablodur, $D$ sınıf büyüklüklerini, $D_1$ dereceleri içerir ve $X$ tersinirdir (Kısım 4.2).

Demek ki $M_i$'lerin özvektörlerden oluşan ortak bir tabanı vardır. Bir ortak özuzay, sabit bir $\lambda$ listesi için, her $i$ ile $M_iv = \lambda_iv$ olan $v$'lerin kümesidir. $v$'yi $w^\chi$ tabanında yazın. O zaman yalnızca, her $i$ için $w^\chi_i = \lambda_i$ özdeğerli, yani $w^\chi = \lambda$ olan $w^\chi$'ler görülebilir. Demek ki her ortak özuzay bir doğrudur. Burnside tabloları bu yolla hesapladı: $\mathbb{C}^r$'yi $M_2$'nin özuzaylarına ayırın, bunların her birini $M_3$ ile ayırın ve böyle devam edin. Sonunda her $\chi$ için bir tane olmak üzere $r$ doğru kalır.

$\chi$'nin doğrusunda $w$'yi, $w_1 = 1$ olacak biçimde ölçekleyin. O zaman $\chi(g_k) = \chi(1)w_k/|C_k|$ olur ve derece normdan gelir. $k^*$, $g_k^{-1}$'in sınıfı olsun. O zaman $w_{k^*} = |C_k|\overline{\chi(g_k)}/\chi(1)$'dir ve $\langle \chi, \chi \rangle = 1$ şuna dönüşür:
$$ \chi(1)^2 = |G| \Big/ \sum_{k=1}^{r}\frac{w_kw_{k^*}}{|C_k|} . $$
@fig:ctab-dixon bunu $S_4$ için çalıştırır. Orada transpozisyonların matrisinin beş farklı özdeğeri vardır, bu yüzden bu matris $\mathbb{C}^5$'i tek başına doğrulara ayırır.

::: figure fig:ctab-dixon {fig=a8-ctab-dixon width=0.95}
Solda: $S_4$'ün transpozisyonlar sınıfının $M$ matrisi, $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$, $(1\ 2\ 3\ 4)$ elemanlarının sınıflarının tabanında. Sağda: $6, -6, 0, 2, -2$ özdeğerleri, $w_1 = 1$ olan özvektörler ve tablonun $\chi(1)w_k/|C_k|$ satırları.
:::

$S_3$ için, Kısım 4.6'daki $1$, $t$ ve $c$ sınıflarıyla, sınıf sabitleri şunu verir:
$$ M_t = \begin{pmatrix} 0 & 1 & 0 \\ 3 & 0 & 3 \\ 0 & 2 & 0 \end{pmatrix} . $$
$\lambda$ özdeğerli bir $(1, w_t, w_c)$ özvektörü için $w_t = \lambda$, $3 + 3w_c = \lambda^2$ ve $2\lambda = \lambda w_c$'dir. $\lambda \ne 0$ ise bu $w_c = 2$ ve $\lambda = \pm 3$ verir. $\lambda = 0$ ise $w = (1, 0, -1)$ verir. $(1, 3, 2)$ ve $(1, -3, 2)$ vektörleri $s = \sum_k w_kw_{k^*}/|C_k| = 6$, dolayısıyla $\chi(1) = 1$ ve $1, 1, 1$ ile $1, -1, 1$ satırlarını verir. $(1, 0, -1)$ vektörü $s = 1 + 0 + \frac{1}{2} = \frac{3}{2}$, dolayısıyla $\chi(1)^2 = 4$ ve $2, 0, -1$ satırını verir.

## Dixon'ın yöntemi

Özdeğerler cebirsel sayılardır ve onlarla kesin hesap yavaştır. Dixon 1967'de aynı adımları bir $p$ asalı modülünde yaptı ve böylece **Burnside-Dixon algoritması**nı (Burnside-Dixon algorithm) verdi. $e$, $G$'nin üssü olsun. Her $\chi(g)$, $e$. birim köklerinin bir toplamıdır, bu yüzden $\zeta_e = e^{2\pi i/e}$ olmak üzere $\mathbb{Z}[\zeta_e]$ içindedir. $p^2 > 4|G|$ olan bir $p \equiv 1 \pmod{e}$ asalı seçin. $|G|$'nin her asal çarpanı $e$'yi böler, bu yüzden $p$, $|G|$'yi bölmez.

$\mathbb{F}_p^\times$ grubu, mertebesi $p - 1$ olan devirli bir gruptur, bu yüzden mertebesi $e$ olan bir $z$ elemanı vardır. O zaman $z$, $\Phi_e$ siklotomik polinomunun $\mathbb{F}_p$'deki bir köküdür. $\Phi_e$ polinomu indirgenemezdir (A5, Bölüm 7), dolayısıyla $\mathbb{Z}[\zeta_e] \cong \mathbb{Z}[x]/(\Phi_e)$'dir ve $\theta(\zeta_e) = z$ olan bir $\theta: \mathbb{Z}[\zeta_e] \to \mathbb{F}_p$ halka homomorfizması vardır. Bu, $p \nmid b$ olan $a/b$ kesirlerine genişler. Yukarıdakilerin hepsine $\theta$'yı uygulayın.

- $\chi(1)^2 \le |G| < p^2/4$ olduğundan her $\chi(1)$, $p/2$'den küçüktür. Her $|C_k|$, $|G|$'yi böler. Demek ki $p$ bunların hiçbirini bölmez ve $\theta(w^\chi)$'ler tanımlıdır. Bunlar, $p$ modülünde $M_i$ matrislerinin ortak özvektörleridir.
- $\mathbb{F}_p$ üzerinde bağımsızdırlar. $XDX^* = |G|I$ satır bağıntısı $\det X \cdot \overline{\det X} \cdot \prod_k|C_k| = |G|^r$ verir ve sağ taraf $p$ modülünde $0$ değildir. Demek ki $\theta(\det X) \ne 0$'dır.
- $\mathbb{C}$ üzerindeki gibi, $p$ modülünde her ortak özuzay bir doğrudur.

Bu doğru bize önce $d = \chi(1)$'i, $\mathbb{F}_p$'de $d^2 = |G|/s$'nin $d < p/2$ olan kökü olarak, sonra $x_k = \theta(\chi(g_k)) = dw_k/|C_k|$'yi verir. Son adım $x_k$'yi $\mathbb{Z}[\zeta_e]$'ye geri yükseltir. $g = g_k$ ve $m_t$, $\rho(g)$'nin $\zeta_e^t$ özdeğerlerinin sayısı olsun; böylece $\chi(g) = \sum_t m_t\zeta_e^t$ olur. Bir geometrik seriyi toplamak şunu verir:
$$ m_t = \frac{1}{e}\sum_{l=0}^{e-1}\chi(g^l)\zeta_e^{-tl} . $$
$\theta$'yı uygulayın. $0 \le m_t \le \chi(1) < p$ olduğundan $m_t$'nin kalanı $m_t$'yi belirler. $\chi(g^l)$ değerleri kuvvet dönüşümünü, yani her $k$ ve $l$ için $g_k^l$'nin sınıfını gerektirir.

::: algorithm alg:ctab-dixon (Burnside-Dixon algoritması)
Girdi: çarpım tablosuyla verilen sonlu bir $G$ grubu. Çıktı: $G$'nin, değerleri $\mathbb{Z}[\zeta_e]$ içinde olan karakter tablosu.

1. $1$'in sınıfı birinci olmak üzere sınıfları, $a_{ijk}$ sınıf sabitlerini, $e$ üssünü, kuvvet dönüşümlerini ve $p^2 > 4|G|$ olan en küçük $p \equiv 1 \pmod e$ asalını hesaplayın.
2. Tek bir uzaydan, $\mathbb{F}_p^r$'den oluşan listeyle başlayın. $i = 2, \dots, r$ için, boyutu $1$'den büyük her uzayın yerine onun $M_i$ için $p$ modülündeki özuzaylarını koyun. $r$ doğru kalmazsa başarısızlık bildirin.
3. Her doğru için $w_1 = 1$ olan $w$'yi seçin. $s = \sum_k w_kw_{k^*}/|C_k|$'yi ve $p$ modülünde $d^2 = |G|/s$'nin $d < p/2$ kökünü hesaplayın.
4. $x_k = dw_k/|C_k|$ olsun. Her $k$ sınıfı ve her $t < e$ için $p$ modülünde $m_t = \frac{1}{e}\sum_l x_{k,l}z^{-tl}$'yi hesaplayın; burada $x_{k,l}$, $x$'in $g_k^l$'nin sınıfındaki değeridir. $\chi(g_k) = \sum_t m_t\zeta_e^t$ döndürün.
:::

`examples/A8/chartab` paketi bu adımları izler. $a_{ijk}$ için ikilileri çarpım tablosu üzerinde sayar. 2\. adım aşağıdaki döngüdür; burada `eigenspace`, $\lambda$ için $M_i$'nin `B`'nin gerdiği uzay içindeki özuzayının bir tabanını döndürür.

```go file=examples/A8/chartab/chartab.go region=dixon
start := make([][]int64, r)
for k := range start {
    start[k] = make([]int64, r)
    start[k][k] = 1
}
spaces := [][][]int64{start}
for i := 1; i < r; i++ {
    var next [][][]int64
    for _, B := range spaces {
        if len(B) == 1 {
            next = append(next, B)
            continue
        }
        for lambda := int64(0); lambda < p; lambda++ {
            if E := eigenspace(a[i], B, lambda, p); len(E) > 0 {
                next = append(next, E)
            }
        }
    }
    spaces = next
}
```

Tek bir `w` vektörü için 3. ve 4. adımlar şöyledir. Burada `z`'nin $p$ modülünde mertebesi $e$'dir, `pow[k][l]`, $g_k^l$'nin sınıfıdır ve değer, Bölüm 3'teki gibi, $\zeta_e$'nin bir polinomu olarak saklanır.

```go file=examples/A8/chartab/chartab.go region=values
s := int64(0)
for k := range w {
    s = mod(s+w[k]*w[inv[k]]%p*inverse(int64(cl.Size[k]), p), p)
}
d2 := order % p * inverse(s, p) % p
d := int64(1)
for d < p && d*d%p != d2 {
    d++
}
x := make([]int64, r) // chi(Rep[k]) modulo p
for k := range x {
    x[k] = d * w[k] % p * inverse(int64(cl.Size[k]), p) % p
}
for k := range x {
    v := characters.Int(e, 0)
    for t := 0; t < e; t++ {
        m := int64(0)
        for l := 0; l < e; l++ {
            m = mod(m+x[pow[k][l]]*power(z, int64((e-t)*l%e), p), p)
        }
        m = m * inverse(int64(e), p) % p
        v.C[t].SetInt64(m)
    }
    T[n] = append(T[n], v)
}
```

Bir tablo kullanılmadan önce kontrol edilmelidir. İkinci algoritma bir tabloyu Bölüm 3 ve 4'ün olgularıyla test eder.

::: algorithm alg:ctab-check (Bir tabloyu kontrol etme)
Girdi: $G$'nin sınıfları ve değerleri $\mathbb{Q}(\zeta_m)$ içinde olan bir $T$ tablosu. Çıktı: başarı ya da geçilemeyen ilk test.

1. Satırların ortonormal olduğunu @alg:chor-inner ile test edin.
2. Bütün $c$ ve $d$ sınıfları için $\sum_\chi \chi(g_c)\overline{\chi(g_d)} = \delta_{cd}|G|/|C_c|$ olduğunu test edin.
3. Her derecenin $|G|$'yi bölen pozitif bir tam sayı olduğunu ve derecelerin karelerinin toplamının $|G|$ olduğunu test edin.
:::

```go file=examples/A8/chartab/chartab.go region=check
for i := range T {
    for j := range T {
        want := characters.Int(m, 0)
        if i == j {
            want = characters.Int(m, 1)
        }
        if !characters.Equal(characters.Inner(cl, T[i], T[j]), want) {
            return fmt.Errorf("the rows %d and %d are not orthonormal", i, j)
        }
    }
}
for c := range r {
    for d := range r {
        s, want := characters.Int(m, 0), characters.Int(m, 0)
        for _, chi := range T {
            s = s.Add(chi[c].Mul(chi[d].Conj()))
        }
        if c == d {
            want = characters.Int(m, int64(n/cl.Size[c]))
        }
        if !characters.Equal(s, want) {
            return fmt.Errorf("the columns %d and %d fail column orthogonality", c, d)
        }
    }
}
sum := int64(0)
for _, chi := range T {
    q, ok := chi[cl.Of[0]].Rational()
    if !ok || !q.IsInt() || q.Sign() <= 0 || int64(n)%q.Num().Int64() != 0 {
        return fmt.Errorf("the degree %v does not divide %d", chi[cl.Of[0]].C, n)
    }
    sum += q.Num().Int64() * q.Num().Int64()
}
if sum != int64(n) {
    return fmt.Errorf("the squares of the degrees add up to %d, not %d", sum, n)
}
```

3\. adımdaki bölünebilme Bölüm 7'nin bir teoremidir, burada ise bir test daha sağlar. Testler algoritmayı bu kitabın grupları üzerinde çalıştırır ve her sonucu kontrol eder. Asallar $S_3$ için $7$, $S_4$ ve $\mathrm{SL}_2(\mathbb{F}_3)$ için $13$, $A_5$ için $31$, $S_5$ için $61$ ve $\mathrm{GL}_2(\mathbb{F}_3)$ için $73$'tür. $S_4$'ün tablosu Kısım 4.1'deki tablodur. $A_5$ için program $\varphi$'yi $1 + \zeta_{30}^6 + \zeta_{30}^{24}$ olarak bulur ve $\varphi^2 = \varphi + 1$ eşitliğini kontrol eder. Dereceler $S_5$ için $1, 1, 4, 4, 5, 5, 6$, $\mathrm{SL}_2(\mathbb{F}_3)$ için $1, 1, 1, 2, 2, 2, 3$ ve $\mathrm{GL}_2(\mathbb{F}_3)$ için $1, 1, 2, 2, 2, 3, 3, 4$'tür. Testler, $D_4$ ile $Q_8$'in aynı tabloyu verdiğini de doğrular.

::: check chk:ctab-dixon
1. $M_i$'nin $w^\chi$ üzerindeki özdeğeri neden $w^\chi_i$ bileşenine eşittir?
2. $A_5$ için $e$'yi bulun ve $p = 31$'in iki koşulu da sağladığını kontrol edin.
3. @fig:ctab-dixon içindeki $(1, 2, -1, 0, -2)$ özvektöründen $\chi(1)$'i hesaplayın.
:::
