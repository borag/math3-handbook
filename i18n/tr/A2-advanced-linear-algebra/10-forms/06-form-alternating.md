---
title: Alterne formlar
source: content/A2-advanced-linear-algebra/10-forms/06-form-alternating.md
source_hash: "68909dc1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Alterne ve çarpık simetrik formlar

Düzlemin işaretli alanı $u_1v_2 - u_2v_1$, $u = v$ olduğunda 0 verir. Bu özelliğe sahip formların ortogonal tabanı yoktur ama kendilerine ait bir normal biçimleri vardır ve bu biçim Sylvester yasasından daha basittir.

::: definition def:form-alternating (Alterne form)
$V$ üzerinde bir çift doğrusal $B$ formu, $V$'deki her $v$ için $B(v, v) = 0$ olduğunda **alterne form** (alternating form) adını alır.
:::

::: lean def:form-alternating
:::

Alterne bir form çarpık simetriktir. Bunu görmek için $0 = B(u + v, u + v) = B(u, u) + B(u, v) + B(v, u) + B(v, v) = B(u, v) + B(v, u)$ açılımına bakın. Tersine, çarpık simetrik bir formda $B(v, v) = -B(v, v)$ olur, yani $2B(v, v) = 0$ olur ve $1 + 1 \neq 0$ ise form alternedir. Karakteristik 2'de çarpık simetrik, simetrik demektir ve alterne formlar köşegeni sıfır olan simetrik formlardır. Matrislerde $B$, ancak ve ancak $A^{\mathsf T} = -A$ ise ve her köşegen elemanı 0 ise alternedir.

İşte üç örnek.

- $F^2$ üzerindeki işaretli alan; matrisi $J_1 = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$'dir. Sütunları $u$ ve $v$ olan matrisin determinantıdır.
- $F^{2m}$ üzerindeki standart form $\omega(x, y) = \sum_{k=1}^{m} (x_ky_{m+k} - x_{m+k}y_k)$; matrisi $J_m = \begin{pmatrix} 0 & I_m \\ -I_m & 0 \end{pmatrix}$'dir. Mekanikte $x_k$ bir konumdur, $x_{m+k}$ ona karşılık gelen momentumdur ve $\omega$, bu çiftlerin $m$ düzlemindeki işaretli alanları toplar.
- $\mathbb{R}^3$'te sabit bir $a$ için $B(u, v) = a \cdot (u \times v)$ formu, yani $a$, $u$ ve $v$ üzerine kurulan kutunun hacmi. $B(u, v) = v \cdot (a \times u)$ olduğundan $u$ vektörü, ancak ve ancak $a \times u = 0$ ise radikaldedir. Yani $a \neq 0$ için radikal, $a$'dan geçen doğrudur.

## Simplektik tabanlar

::: definition def:form-symplectic-basis (Simplektik taban)
$B$, $V$ üzerinde alterne bir form olsun. $B$ için bir **simplektik taban** (symplectic basis), $V$'nin $e_1, \dots, e_m, f_1, \dots, f_m, z_1, \dots, z_r$ tabanıdır; her $k$ için $B(e_k, f_k) = 1$ olur ve $x$ listede $y$'den önce gelmek üzere diğer her $x$, $y$ taban vektörü çifti için $B(x, y) = 0$ olur.
:::

::: lean def:form-symplectic-basis
:::

$B$ çarpık simetrik olduğundan $B(f_k, e_k) = -1$ olur. Simplektik bir tabanda $B$'nin matrisi, $J_m$ matrisine $r$ tane sıfır satır ve sütun eklenerek elde edilen matristir ve $z_j$ vektörleri radikali gerer.

::: theorem thm:form-symplectic-basis (Simplektik tabanlar) {lean="none: Mathlib has the symplectic group, but not the symplectic basis of an alternating form"}
Herhangi bir cisim üzerinde sonlu boyutlu bir $V$ uzayındaki her alterne $B$ formunun bir simplektik tabanı vardır. Dolayısıyla $B$'nin rankı çift bir $2m$ sayısıdır ve $V$ üzerindeki iki alterne formun matrisleri, ancak ve ancak rankları aynıysa kongrüenttir.
:::

::: proof
$\dim V$ üzerinden tümevarım kullanırız. $B = 0$ ise her taban $m = 0$ ile simplektiktir. Değilse $B(u, w) \neq 0$ olan $u$ ve $w$ alalım ve $e_1 = u$, $f_1 = w/B(u, w)$ olsun. Bu durumda $B(e_1, f_1) = 1$ olur ve her $c$ için $B(e_1, ce_1) = 0$ olduğundan $e_1$ ile $f_1$ bağımsızdır. $W$, $B(e_1, v) = 0$ ve $B(f_1, v) = 0$ olan $v$ vektörlerinin kümesi olsun. $V$'deki her $v$ için
$$ v' = v - B(v, f_1)e_1 + B(v, e_1)f_1 $$ {#eq:form-symplectic-step}
vektörü $W$'dedir. Gerçekten de çarpık simetriklikten dolayı $B(e_1, v') = B(e_1, v) + B(v, e_1) = 0$ ve $B(f_1, v') = B(f_1, v) + B(v, f_1) = 0$ olur. Böylece $V = \operatorname{span}(e_1, f_1) + W$ olur. $B(e_1, ae_1 + bf_1) = b$ ve $B(f_1, ae_1 + bf_1) = -a$ olduğundan toplam direkttir. Tümevarımla, $B$'nin $W$'ye kısıtlaması için $W$'nin bir simplektik tabanı vardır; $e_1$ ve $f_1$ eklenince $V$ için bir simplektik taban elde edilir. Rank, sıfır satır ve sütunlu $J_m$ matrisinin rankıdır, yani $2m$'dir. Aynı ranktaki iki form uygun tabanlarda bu matrise sahiptir, dolayısıyla matrisleri kongrüenttir.
:::

Yani alterne bir formun tek bir değişmezi vardır: rankı. Cismin bir rolü yoktur. Özellikle dejenere olmayan alterne bir form yalnızca boyutu çift sayı olan bir uzayda vardır. $1 + 1 \neq 0$ olan bir cisim üzerinde bu, matrisler hakkında kısa bir sonuç verir: mertebesi tek sayı olan çarpık simetrik bir matris tekildir (@exr:form-odd-skew).

İspat yine bir algoritmadır. Her adım, kalan vektörler arasında $B(u, w) \neq 0$ olan bir çift bulur ve diğer vektörleri @eq:form-symplectic-step ile $W$'ye taşır.

::: algorithm alg:form-symplectic-basis (Simplektik taban)
1. girdi: $F^n$ üzerinde alterne bir formun $A$ matrisi
2. $R \leftarrow (e_1, \dots, e_n)$, standart taban
3. $R$'de $B(u, w) \neq 0$ olan $u$, $w$ varken:
4. | $e \leftarrow u$, $f \leftarrow w/B(u, w)$ ve $u$ ile $w$'yu $R$'den çıkarın
5. | $R$'deki her $v$ için: $v \leftarrow v - B(v, f)e + B(v, e)f$
6. | $e$'yi $e$ listesine, $f$'yi $f$ listesine ekleyin
7. $e$'leri, $f$'leri ve radikali geren $R$'yi döndürün
:::

Yazıldığı gibi, 3. satırdaki arama $B$'yi $O(n^2)$ çift üzerinde, her biri $O(n^2)$ işlemle hesaplayabilir. $B$'nin $R$'nin vektörleri üzerindeki matrisini tutar ve yok etmede olduğu gibi her turdan sonra güncellersek, toplam maliyet $F$'de $O(n^3)$ işlemdir. `SymplecticBasis` Go fonksiyonu, `field` paketinin herhangi bir cismi üzerinde algoritmayı izler.

```go file=examples/A2/forms/forms.go region=symplectic
for {
    i, j := -1, -1 // find a pair with B(v_i, v_j) != 0
    for x := 0; x < len(rest) && i < 0; x++ {
        for y := x + 1; y < len(rest); y++ {
            if !f.IsZero(form(f, a, rest[x], rest[y])) {
                i, j = x, y
                break
            }
        }
    }
    if i < 0 {
        break // B is zero on the span of the rest: the radical
    }
    e := rest[i]
    c := f.Inv(form(f, a, e, rest[j]))
    g := make([]E, n) // g = v_j / B(e, v_j), so B(e, g) = 1
    for k := range g {
        g[k] = f.Mul(c, rest[j][k])
    }
    es, fs = append(es, e), append(fs, g)
    var next [][]E
    for k, v := range rest {
        if k == i || k == j {
            continue
        }
        s, t := f.Neg(form(f, a, v, g)), form(f, a, v, e)
        w := make([]E, n) // w = v - B(v, g) e + B(v, e) g
        for l := range w {
            w[l] = f.Add(v[l], f.Add(f.Mul(s, e[l]), f.Mul(t, g[l])))
        }
        next = append(next, w)
    }
    rest = next
}
```

::: example ex:form-symplectic ($\mathbb{Q}^4$'ün bir simplektik tabanı)
$B$'nin matrisi şu olsun:
$$ A = \begin{pmatrix} 0 & 1 & 1 & 2 \\ -1 & 0 & 2 & 1 \\ -1 & -2 & 0 & 1 \\ -2 & -1 & -1 & 0 \end{pmatrix} . $$
$B(v_1, v_2) = 1$ olduğundan ilk çift $e_1 = v_1$ ve $f_1 = v_2$'dir. 5. adım $v_3$'ü $v_3 + 2e_1 - f_1 = (2, -1, 1, 0)$ ile, $v_4$'ü $v_4 + e_1 - 2f_1 = (1, -2, 0, 1)$ ile değiştirir. Bu iki vektör $B = 4$ verir, dolayısıyla $e_2 = (2, -1, 1, 0)$ ve $f_2 = \frac14(1, -2, 0, 1)$ olur. Formun rankı 4'tür ve form dejenere olmayan bir formdur.
:::

Örnekteki 4 sayısı bir rastlantı değildir. $4 \times 4$ alterne bir matris için $\operatorname{Pf}(A) = a_{12}a_{34} - a_{13}a_{24} + a_{14}a_{23}$ sayısı [Pfaffian]{.idx} adını alır; burada $1 - 1 + 4 = 4$ ve $\det A = \operatorname{Pf}(A)^2 = 16$ olur. Mertebesi çift bir $2m$ sayısı olan her alterne matrisin bir Pfaffian'ı vardır. Bu, matrisin elemanlarında $m$. dereceden bir polinomdur ve $\det A = \operatorname{Pf}(A)^2$ ile $\operatorname{Pf}(P^{\mathsf T}AP) = \det P \cdot \operatorname{Pf}(A)$ eşitliklerini sağlar. Yani alterne bir matrisin determinantı her zaman bir karedir. Bu olguları burada ispatlamıyoruz.

@fig:form-symplectic içindeki resim, $n = 2$ durumunu gösterir.

::: figure fig:form-symplectic {fig=a2-form-symplectic width=0.95}
$\mathbb{R}^2$ üzerindeki işaretli alan. Solda: $B(u, v)$, $u$ ve $v$ üzerine kurulan paralelkenarın (renkli) alanıdır; $u$'dan $v$'ye dönüş saat yönünün tersine olduğu için pozitiftir. $v$, $u$ çifti aynı alanı $-$ işaretiyle verir. Sağda: üç simplektik taban $e$, $f$ (renkli, gri ve siyah). Paralelkenarlarının şekilleri farklıdır ama alanları aynıdır, 1'dir ve birini diğerine götüren her $P$ matrisinde $\det P = 1$ olur.
:::

Boyut 2 olduğunda bir $P$ taban değişimi, işaretli alanı ancak ve ancak $\det P = 1$ ise korur. $2m$ boyutunda $P^{\mathsf T}J_mP = J_m$ olan matrislerin oluşturduğu gruba [simplektik grup]{.idx} denir. $m \ge 2$ için bunlar, determinantı 1 olan matrislerden daha azdır: $m$ alanın toplamı olan $\omega$'yı korurlar ve sürtünmesiz bir mekanik sistemin akışı da onu korur.

::: check chk:form-alternating
$\mathbb{Q}^3$ üzerinde $B(x, y) = x_1y_3 - x_3y_1 + 2x_2y_3 - 2x_3y_2$ formunun bir simplektik tabanını ve rankını bulun.
:::
