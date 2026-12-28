---
title: "İndirgenemez modüller"
source: content/A9-lie-algebras/02-sl2-representations/03-sltw-irreducible.md
source_hash: "0a99cfbf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## V(m) modülleri

::: definition def:sltw-irreducible-module ($V(m)$ modülü) {lean="none: Mathlib has no explicit module V(m) of sl2 with its standard basis"}
Bir $m \ge 0$ tam sayısı için $V(m)$, $\mathbb{C}$ üzerinde $x$ ve $y$'nin derecesi $m$ olan homojen polinomlarının, @eq:sltw-operators operatörleriyle birlikte modülüdür. Standart tabanı şudur:
$$ v_i = \frac{1}{i!} f^i x^m = \binom{m}{i} x^{m-i} y^i, \qquad i = 0, 1, \dots, m . $$ {#eq:sltw-standard-basis}
:::

İkinci eşitlik, $f^i x^m = m(m - 1) \cdots (m - i + 1)\, x^{m-i}y^i$ olduğundan geçerlidir. Binom katsayıları $0$ değildir, dolayısıyla $v_i$'ler bir taban oluşturur ve $\dim V(m) = m + 1$'dir. @fig:sltw-ladder, $m = 4$ için bu taban üzerindeki etkiyi gösterir.

::: figure fig:sltw-ladder {fig=a9-sltw-ladder width=0.95}
Standart tabanı üzerinde $V(4)$ modülü; $4, 2, 0, -2, -4$ ağırlıkları alttadır. $f$'nin sağa giden okların üzerindeki katsayıları $1, 2, 3, 4$'tür. $e$'nin sola giden okların üzerindeki katsayıları $4, 3, 2, 1$'dir.
:::

## Sınıflandırma

::: theorem thm:sltw-classification (Karmaşık sayılar üzerinde $\mathfrak{sl}_2$'nin indirgenemez modülleri) {lean="none: this library has only that the weight is a natural number, not the classification of the irreducible modules"}
1. $V$, $\mathfrak{sl}_2(\mathbb{C})$ üzerinde, ağırlığı $\lambda$ olan bir $v_0$ ilkel vektörü bulunan bir modül olsun. $v_{-1} = 0$ ve $i \ge 0$ için $v_i = f^iv_0/i!$ koyun. O zaman bütün $i \ge 0$ için
$$ h v_i = (\lambda - 2i) v_i, \qquad f v_i = (i + 1) v_{i+1}, \qquad e v_i = (\lambda - i + 1) v_{i-1} . $$ {#eq:sltw-action}
2. Buna ek olarak $\dim V$ sonlu ise $\lambda$ bir $m \ge 0$ tam sayısıdır. $v_0, \dots, v_m$ vektörleri doğrusal bağımsızdır, $i > m$ için $v_i = 0$'dır ve $v_0, \dots, v_m$'nin germesi $V$'nin indirgenemez bir alt modülüdür.
3. Her $m \ge 0$ için $V(m)$ modülü indirgenemezdir ve $\mathfrak{sl}_2$ üzerinde boyutu $m + 1$ olan her indirgenemez modül $V(m)$'ye izomorftur.
:::

::: proof
1\. madde için @lem:sltw-commutation lemmasının ilk kuralı $hf^iv_0 = f^i(h - 2i)v_0 = (\lambda - 2i)f^iv_0$ verir. $f$'nin formülü tanımın kendisidir: $fv_i = f^{i+1}v_0/i! = (i + 1)v_{i+1}$. $i \ge 1$ için @eq:sltw-ef-primitive, $ev_i = i(\lambda - i + 1)f^{i-1}v_0/i! = (\lambda - i + 1)v_{i-1}$ verir ve $ev_0 = 0$'dır.

2\. madde için, $0$ olmayan $v_i$ vektörlerinin ağırlıkları, birbirinden farklı olan $\lambda - 2i$'dir, dolayısıyla bu vektörler doğrusal bağımsızdır. Demek ki yalnızca sonlu sayıda $v_i$ sıfırdan farklıdır. $v_i = 0$ ise $f$'nin formülü gereğince $v_{i+1} = 0$'dır. Demek ki $v_0, \dots, v_m$'nin hepsi sıfırdan farklı ve $i > m$ için $v_i = 0$ olan bir $m \ge 0$ vardır. $e$'nin formülü $i = m + 1$ ile $0 = ev_{m+1} = (\lambda - m)v_m$ olur ve $v_m \ne 0$'dır, dolayısıyla $\lambda = m$'dir. @eq:sltw-action gereğince $v_0, \dots, v_m$'nin $U$ germesi bir alt modüldür.

$W \ne 0$, $U$'nun bir alt modülü olsun ve $W$ içinde, $a_N \ne 0$ ve $N \le m$ olan bir $w = a_0v_0 + \dots + a_Nv_N$ alın. Ona $e$'yi $N$ kez uygulayın. $i < N$ olan terimler $0$'a gider ve
$$ e^Nw = a_N\, m(m - 1) \cdots (m - N + 1)\, v_0 . $$ {#eq:sltw-climb}
Katsayı $0$ değildir, çünkü $N \le m$'dir. Demek ki $v_0 \in W$'dir. O zaman bütün $i$ için $v_i = f^iv_0/i! \in W$'dir ve $W = U$'dur. Demek ki $U$ indirgenemezdir.

3\. madde için, $x^m$, $V(m)$ içinde ağırlığı $m$ olan bir ilkel vektördür ve 1. maddenin ondan kurduğu vektörler @eq:sltw-standard-basis standart tabanıdır. Bunlar $V(m)$'yi gerer, dolayısıyla $V(m)$, 2. madde gereğince indirgenemezdir. $V$, boyutu $m + 1$ olan herhangi bir indirgenemez modül olsun. @prop:sltw-primitive-exists gereğince bir $v_0$ ilkel vektörü vardır; 2. madde gereğince ağırlığı bir $n \ge 0$ tam sayısıdır ve $v_0, \dots, v_n$ indirgenemez bir alt modül gerer. $V$ indirgenemez olduğundan bu alt modül $V$'dir. Demek ki $n = m$'dir. $v_i$'yi standart tabanın $i$ indisli vektörüne götüren $V \to V(m)$ doğrusal dönüşümü birebir örtendir ve $e$, $h$ ve $f$ ile değişmelidir, çünkü her iki taraf da $\lambda = m$ ile @eq:sltw-action formüllerine uyar. Demek ki bu bir izomorfizmadır.
:::

Demek ki sonlu boyutlu herhangi bir modülde ağırlığı $m$ olan herhangi bir ilkel vektör $V(m)$'nin bir kopyasını üretir. Bu kopyanın ağırlıkları $m, m - 2, \dots, -m$'dir ve her birinin ağırlık uzayının boyutu $1$'dir. $v_0$'ın ürettiği alt modüle $v_0$'ın [dizi]{.idx}si denir.

::: example ex:sltw-v2-v4 (V(2) ve V(4) için matrisler)
$V(2)$'de standart taban $v_0 = x^2$, $v_1 = 2xy$, $v_2 = y^2$'dir. @eq:sltw-action gereğince operatörlerin matrisleri şunlardır:
$$ e = \begin{bmatrix} 0 & 2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}, \qquad h = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -2 \end{bmatrix}, \qquad f = \begin{bmatrix} 0 & 0 & 0 \\ 1 & 0 & 0 \\ 0 & 2 & 0 \end{bmatrix} . $$
Burada $ef = \operatorname{diag}(2, 2, 0)$ ve $fe = \operatorname{diag}(0, 2, 2)$'dir, dolayısıyla $ef - fe = h$'dir.

$V(4)$'te @eq:sltw-action gereğince $ef$, $v_i$ üzerinde $(i + 1)(4 - i)$ skaleri, $fe$ ise $i(5 - i)$ skaleridir. Değerler $4, 6, 6, 4, 0$ ve $0, 4, 6, 6, 4$'tür. Bunların $4, 2, 0, -2, -4$ farkları ağırlıklardır.
:::

::: algorithm alg:sltw-matrices (V(m) üzerinde e, h ve f'nin matrisleri)
Girdi: bir $m \ge 0$ tam sayısı. Çıktı: $V(m)$ üzerinde $e$, $h$, $f$'nin $v_0, \dots, v_m$ standart tabanındaki, elemanları tam sayı olan matrisleri.

1. Satırları ve sütunları $0$'dan $m$'ye kadar numaralanmış, büyüklüğü $m + 1$ olan üç sıfır matrisle başlayın.
2. $i = 0, \dots, m$ için $h$'nin $(i, i)$ yerine $m - 2i$ koyun.
3. $i = 1, \dots, m$ için $e$'nin $(i - 1, i)$ yerine $m - i + 1$, $f$'nin $(i, i - 1)$ yerine $i$ koyun.
:::

```go file=examples/A9/sl2/sl2.go region=matrices
for i := 0; i <= m; i++ {
    h[i][i].SetInt64(int64(m - 2*i))
    if i > 0 {
        e[i-1][i].SetInt64(int64(m - i + 1)) // e v_i = (m-i+1) v_(i-1)
        f[i][i-1].SetInt64(int64(i))         // f v_(i-1) = i v_i
    }
}
```

Paketin testleri $m \le 10$ için $V(m)$ üzerinde $[e, f] = h$, $[h, e] = 2e$ ve $[h, f] = -2f$ eşitliklerini kontrol eder.

Demek ki, bir modülün tanımında bunu isteyen hiçbir şey olmasa da, $h$'nin indirgenemez bir modül üzerindeki özdeğerleri tam sayıdır. Ayrıca boyut, indirgenemez bir modülü belirler. $\mathfrak{sl}_2$ basit olduğundan (@thm:lalg-sl2-simple) $\mathfrak{sl}_2$'nin adjoint modülü indirgenemezdir ve boyutu $3$'tür, dolayısıyla $V(2)$'dir. @exr:sltw-adjoint onun içindeki standart tabanı bulur.

::: check chk:sltw-irreducible
1. $V(1)$ üzerinde $e$ ve $f$'nin matrislerini yazın ve @eq:lalg-efh ile karşılaştırın.
2. Sonlu boyutlu indirgenemez bir modülün ağırlıkları arasında $3$ ve $2$ aynı anda bulunabilir mi?
3. Sonlu boyutlu bir modülün, ağırlığı $6$ olan bir ilkel vektörü vardır. Boyutu hakkında ne söyleyebilirsiniz?
:::
