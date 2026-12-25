---
title: Matris halkası üzerinde modüller
source: content/A6-modules/14-morita-equivalence/01-mrt-matrices.md
source_hash: "9b0b6fa6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$M_n(k)$ üzerindeki her modül, sütunlardan oluşan $k^n$ basit modülünün kopyalarının toplamıdır (@prop:ssm-matrix-simple, @thm:ssm-ring-modules).

## Bir uzayın iki kopyası

$S = M_2(k)$ olsun ve $N$, bir sol $S$-modülü olsun. $E_{11}$ ve $E_{22}$ idempotentlerinin toplamı $1$, çarpımı $0$'dır, bu yüzden $N = E_{11}N \oplus E_{22}N$ olur. $V = E_{11}N$ olsun. $E_{21}E_{11} = E_{22}E_{21}$ olduğundan $E_{21}$ matrisi $V$'yi $E_{22}N$ içine gönderir, $E_{12}$ ise geri gönderir; ayrıca $E_{12}E_{21} = E_{11}$ ve $E_{21}E_{12} = E_{22}$ olur. Böylece $N = V \oplus E_{21}V$ olur ve $v, v' \in V$ için $v + E_{21}v'$ elemanını $(v, v')$ sütunu olarak yazarız. O zaman
$$ \begin{bmatrix} a & b \\ c & d \end{bmatrix} \begin{bmatrix} v \\ v' \end{bmatrix} = \begin{bmatrix} av + bv' \\ cv + dv' \end{bmatrix} . $$
Demek ki $N$, $V$'nin iki kopyasıdır (@fig:mrt-columns).

::: figure fig:mrt-columns {fig=a6-mrt-columns width=0.85}
$M_2(k)$ üzerindeki bir $N$ modülü, $V = E_{11}N$ olmak üzere $V \oplus E_{21}V$ biçiminde. $E_{21}$ ve $E_{12}$ matrisleri $V$'nin her kopyasını diğerinin üzerine taşır.
:::

## İki geçiş

$R$ bir halka olsun, $n \geq 1$ ve $S = M_n(R)$ olsun. Matris birimlerini $E_{ij}$ ile, $(i, j)$ yerinde $r$ elemanı bulunan ve başka her yerde $0$ olan matrisi $rE_{ij}$ ile gösterin. Bir sol $R$-modülü $M$ için, $M^n$ sütunları $(Am)_i = \sum_j a_{ij}m_j$ ile bir sol $S$-modülü oluşturur. Bir sol $S$-modülü $N$ için, $E_{11}N$ kümesi $r \cdot x = (rE_{11})x$ ile bir sol $R$-modülüdür. $E_{11}(rE_{11}) = rE_{11}$ olduğundan bu, $E_{11}N$'nin bir elemanıdır.

::: theorem thm:mrt-matrix (Matris halkası üzerinde modüller)
$R$ bir halka olsun, $n \geq 1$ ve $S = M_n(R)$ olsun.

1. Her sol $R$-modülü $M$ için, $m \mapsto (m, 0, \dots, 0)$ dönüşümü $M \to E_{11}M^n$ biçiminde bir $R$-modül izomorfizmasıdır.
2. Her sol $S$-modülü $N$ için,
$$ \varphi_N \colon (E_{11}N)^n \to N, \qquad (x_1, \dots, x_n) \mapsto E_{11}x_1 + E_{21}x_2 + \dots + E_{n1}x_n , $$
dönüşümü bir $S$-modül izomorfizmasıdır.
3. $L \mapsto L^n$ ve $U \mapsto \{m : (m, 0, \dots, 0) \in U\}$ dönüşümleri, $M$'nin alt modülleri ile $M^n$'nin alt modülleri arasında birbirinin tersi olan birebir örten eşlemelerdir ve içermeleri korurlar.

Bir $f \colon M \to M'$ homomorfizması, $f$'yi her bileşene uygulayan $f^n$ dönüşümünü verir; $S$-doğrusal bir $g \colon N \to N'$ dönüşümü ise $E_{11}N$'yi $E_{11}N'$ içine gönderir. 1. ve 2. maddedeki izomorfizmalar bu dönüşümlerle değişmelidir.
:::

::: proof
1. $E_{11}(m_1, \dots, m_n) = (m_1, 0, \dots, 0)$ olduğundan $E_{11}M^n$, $(m, 0, \dots, 0)$ sütunlarının kümesidir ve $(rE_{11})(m, 0, \dots, 0) = (rm, 0, \dots, 0)$ olur.

2. $S$ içinde $A E_{j1} = \sum_i a_{ij}E_{i1}$ ve $E_{i1}(aE_{11}) = aE_{i1}$ olur. Böylece
$$ A\varphi_N(x) = \sum_{i,j} a_{ij}E_{i1}x_j = \sum_i E_{i1} \sum_j (a_{ij}E_{11})x_j = \varphi_N(Ax) , $$
olur; burada $Ax$, $S$-modülü $(E_{11}N)^n$ içindeki çarpımdır. Demek ki $\varphi_N$ $S$-doğrusaldır. $\psi(y) = (E_{11}y, E_{12}y, \dots, E_{1n}y)$ olsun; $E_{11}E_{1j} = E_{1j}$ olduğundan bileşenleri $E_{11}N$ içindedir. O zaman $\varphi_N\psi(y) = \sum_j E_{j1}E_{1j}y = \sum_j E_{jj}y = y$ olur. Ayrıca $x_i \in E_{11}N$ olduğundan $\psi\varphi_N(x)_i = E_{1i}\sum_j E_{j1}x_j = E_{11}x_i = x_i$ olur.

3. $L^n$ bir alt modüldür ve $\{m : (m, 0, \dots, 0) \in L^n\} = L$ olur. $U$, $M^n$'nin bir alt modülü olsun ve $L$, $(m, 0, \dots, 0) \in U$ olan $m$ elemanlarının kümesi olsun. $(rE_{11})(m, 0, \dots, 0) = (rm, 0, \dots, 0)$ olduğundan $L$ bir alt modüldür. $u \in U$ için $E_{1i}u$ sütunu $(u_i, 0, \dots, 0)$ olur, bu yüzden $u_i \in L$ olur. Tersine, $E_{i1}$ matrisi $(m, 0, \dots, 0)$ sütununu, $i$. yerinde $m$ bulunan sütuna taşır. Böylece $U = L^n$ olur ve iki dönüşüm birbirinin tersidir. İkisi de içermeleri korur.

$f$ $R$-doğrusal olduğundan $f^n$ matrislerle değişmelidir; $g$ ise her matrisle değişmelidir, bu yüzden $E_{11}N$'yi $E_{11}N'$ içine gönderir ve $g\varphi_N = \varphi_{N'}g^n$ olur.
:::

::: lean thm:mrt-matrix
:::

Madde 3 gereğince $M$, ancak ve ancak $M^n$ basit ise basittir; projektif modüller için aynısını @thm:mrt-keeps teoreminin 4. maddesi gösterir. `examples/A6/morita` içindeki `Glue` fonksiyonu, matrislerle verilen modüller için $\varphi_N$ dönüşümünü hesaplar (@alg:mrt-columns).

::: example ex:mrt-lattices (Alt modüllerin iki kafesi)
$R = k$ ve $M = k$ için, $M_n(k)$ üzerindeki $M^n = k^n$ sütun modülünün, $k$'nin olduğu gibi iki alt modülü vardır ve @prop:ssm-matrix-simple içindeki gibi basittir. $M = k^2$ ve $n = 2$ için $M^2$ modülü, satırları $k^2$ içinde olan $2 \times 2$ matrislerin kümesidir ve $A$, $X \mapsto AX$ ile etki eder. Böylece $M^2 = M_2(k)$ olur; bu, kendi üzerinde sol modül olarak halkanın kendisidir. Alt modülleri, $k^2$'nin $L$ alt uzayları için $L^2$ biçimindedir: satırları $L$ içinde olan matrisler. $\mathbb{F}_q$ üzerinde $q + 1$ doğru vardır, bu yüzden $M_2(\mathbb{F}_q)$'nun $q + 3$ sol ideali vardır. Bu, @prop:artw-left-ideals önermesinin yeniden görünümüdür (@fig:mrt-lattices).
:::

::: figure fig:mrt-lattices {fig=a6-mrt-lattices width=0.95}
$\mathbb{F}_2$ üzerinde eşleşen kafesler. Solda: $M_2(\mathbb{F}_2)$ üzerinde $\mathbb{F}_2^2$'nin ve $\mathbb{F}_2$ üzerinde $\mathbb{F}_2$'nin alt modülleri, her birinde iki tane. Sağda: $M_2(\mathbb{F}_2)$'nin beş sol ideali ve $\mathbb{F}_2^2$'nin beş alt uzayı.
:::

::: algorithm alg:mrt-columns (Matrislerle verilen modüller için iki geçiş) {lean="none: the proof needs modules over a free algebra given by matrices and a long computation, which are not in Lean yet"}
Girdi: bir $p$ asalı, $n \geq 1$ ve $E_{ij}$ ile $t_kI$ için matrislerle verilen, $M_n(R)$ üzerinde bir $N = \mathbb{F}_p^D$ modülü, $R = \mathbb{F}_p\langle t_1, \dots, t_s \rangle$. Çıktı: $E_{11}N$ modülü ve $\varphi_N$'nin matrisi.

1. $E_{ij}E_{kl}$ çarpımının $j = k$ için $E_{il}$, aksi hâlde $0$ olduğunu, $\sum_i E_{ii} = 1$ olduğunu ve her $t_kI$ matrisinin her $E_{ij}$ ile değişmeli olduğunu kontrol edin
2. Sütunları $E_{11}$'in görüntüsünün bir tabanı olan bir $B$ matrisi alın; her $k$ için, $t_k$'nin $E_{11}N$ üzerindeki $T_k$ etkisini bulmak üzere $BT_k = t_kB$ denklemini çözün
3. $E_{j1}B$ bloklarını, $j = 1, \dots, n$, yan yana koyarak $\Phi$ matrisini oluşturun
4. $\Phi$'nin tersinir olduğunu ve $(E_{11}N)^n$ üzerindeki etkiyi $N$ üzerindeki etkiye taşıdığını kontrol edin; $T_1, \dots, T_s$ ve $\Phi$ matrislerini döndürün
:::

```go file=examples/A6/morita/morita.go region=glue
// Glue returns the matrix Phi of steps 3 and 4, in the basis B of Corner,
// and checks it.
func Glue(m MatModule) (Mat, error) {
    c, b, err := Corner(m)
    if err != nil {
        return nil, err
    }
    d := c.D // Check gives dim N = n d, as the E_ii are conjugate
    phi := Zero(m.D, m.D)
    for j := range m.N {
        col := Mul(m.P, m.E[j][0], b) // the image of block j
        for r := range m.D {
            copy(phi[r][j*d:j*d+d], col[r])
        }
    }
    if err := IsoCheck(Columns(c, m.N), m, phi); err != nil {
        return nil, err
    }
    return phi, nil
}
```

Adım 2'deki denklemin bir çözümü vardır, çünkü $t_k$, $E_{11}$ ile değişmelidir ve bu yüzden $E_{11}$'in görüntüsünü kendi içine gönderir.

::: check chk:mrt-matrices
1. $M_3(R)$ üzerindeki $R^3$ sütun modülünü hangi $R$-modülü verir?
2. $M_2(\mathbb{F}_3)$'ün kaç sol ideali vardır?
3. $M_2(R)$ üzerindeki hangi modül $R \oplus R$'den gelir?
:::
