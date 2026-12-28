---
title: Richardson ekstrapolasyonu ve Romberg yöntemi
source: content/N1-calculus/13-numerical/06-num-richardson.md
source_hash: "af2f008c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:num-quadrature içindeki tabloda her yamuk hatası, bir öncekinin yaklaşık dörtte biridir. Bilinen bir yasayı izleyen bir hata tahmin edilebilir ve ortadan kaldırılabilir.

::: proposition prop:num-trapezoid-expansion (Yamuk hatasının baş terimi)
$f$ fonksiyonunun $[a, b]$ üzerinde dört türevi olsun ve her $x$ için $\lvert f^{(4)}(x) \rvert \le M_4$ olsun. O zaman
$$ \Bigl\lvert T_n(f) - \int_a^b f - \frac{h^2}{12} \bigl( f'(b) - f'(a) \bigr) \Bigr\rvert \le \frac{(b - a) h^4}{288} M_4 . $$ {#eq:num-trapezoid-expansion}
:::

::: proof
Orta noktası $\bar t$ olan tek bir $[c, d]$ dilimini alın ve $w$, @lem:num-trapezoid-panel içindeki ağırlık olsun. $v = -w - h^2/12$ alın. O zaman $\int_c^d v = h^3/12 - h^3/12 = 0$ olur ve lemma şunu verir:
$$ \frac{h}{2} \bigl( f(c) + f(d) \bigr) - \int_c^d f = -\int_c^d w f'' = \frac{h^2}{12} \int_c^d f'' + \int_c^d v f'' . $$
$s = t - \bar t$ ile $v = h^2/24 - s^2/2$ olur. Yani $v$, $s$ bakımından çifttir ve dilim üzerinde $\lvert v \rvert \le h^2/12$ sağlanır. @thm:taylor-lagrange teoremi $f''$ için uygulanırsa $f''(t) = f''(\bar t) + f'''(\bar t) s + R(t)$ olur ve $\lvert R(t) \rvert \le M_4 s^2/2$ sağlanır. Sabit terim $f''(\bar t) \int v = 0$ verir. $f'''(\bar t) s$ terimi de 0 verir, çünkü $v s$, $s$ bakımından tek fonksiyondur. Böylece
$$ \Bigl\lvert \int_c^d v f'' \Bigr\rvert = \Bigl\lvert \int_c^d v R \Bigr\rvert \le \frac{h^2}{12} \cdot \frac{M_4}{2} \int_{-h/2}^{h/2} s^2\,ds = \frac{M_4 h^5}{288} . $$
$n$ dilim üzerinden toplayın. $\tfrac{h^2}{12} \int f''$ terimleri, @thm:ftc-second gereğince $\tfrac{h^2}{12} \int_a^b f'' = \tfrac{h^2}{12} (f'(b) - f'(a))$ toplamını verir. Kalanların toplamı ise en fazla $n M_4 h^5/288 = (b - a) h^4 M_4/288$ olur.
:::

::: lean prop:num-trapezoid-expansion
:::

Demek ki $T_n(f) = \int_a^b f + c h^2 + O(h^4)$ olur. Buradaki $c = (f'(b) - f'(a))/12$ sabiti $n$'ye bağlı değildir. $[1, 2]$ üzerinde $1/x$ için $c = (-\tfrac14 + 1)/12 = \tfrac1{16}$ bulunur. $n = 2, 4, 8$ için $T_n - \ln 2 - h^2/16$ farkları $-4.4 \cdot 10^{-4}$, $-3.0 \cdot 10^{-5}$, $-1.9 \cdot 10^{-6}$ değerlerindedir. Düzeltilmiş kural $T_n - h^2 (f'(b) - f'(a))/12$ için hata $O(h^4)$'tür, ama bu kural $f'$ fonksiyonunu gerektirir.

$h^2$ terimini ortadan kaldırmanın türev gerektirmeyen ikinci bir yolu vardır. $I = \int_a^b f$ yazın. $T_n = I + c h^2 + O(h^4)$ ve $T_{2n} = I + c h^2/4 + O(h^4)$ olduğundan şu bileşim $c$'yi bilmeden onu yok eder:
$$ \frac{4 T_{2n} - T_n}{3} = I + O(h^4) $$ {#eq:num-richardson-trapezoid}
Buna **Richardson ekstrapolasyonu** (Richardson extrapolation) denir. Genel kural şudur: $h$ adımıyla hesaplanan bir $A(h)$ niceliği, $q > p$ olmak üzere $A(h) = A + c h^p + O(h^q)$ eşitliğini sağlıyorsa şu geçerlidir:
$$ \frac{2^p A(h/2) - A(h)}{2^p - 1} = A + O(h^q) . $$ {#eq:num-richardson}
$h$'nin iki değeri için hesap yaparız ve bilinen yasa boyunca $h = 0$ limitine ekstrapolasyon yaparız.

Yamuk kuralı için @eq:num-richardson-trapezoid bilinen bir kuralı verir. $h' = h/2$ genişliğinde $2n$ dilim ile şu bulunur:
$$ 4 T_{2n} - T_n = h' \bigl( 2 f_0 + 4 f_1 + 4 f_2 + \cdots + 2 f_{2n} \bigr) - h' \bigl( f_0 + 2 f_2 + 2 f_4 + \cdots + f_{2n} \bigr) , $$
3'e bölündükten sonra bu, @eq:num-simpson içindeki $S_{2n}$ ifadesidir. Simpson kuralı, yamuk kuralının Richardson ekstrapolasyonudur.

Pürüzsüz bir $f$ için $T_n$ hatasının aynı türden daha fazla terimi vardır: $T_n = I + c_1 h^2 + c_2 h^4 + c_3 h^6 + \cdots$, burada $c_j$ sabitleri $n$'ye bağlı değildir. Bu, Euler-Maclaurin formülüdür [@suli2003] ve @prop:num-trapezoid-expansion onun ilk adımıdır. Her Richardson adımı bir terimi daha yok eder. Bir tablo olarak düzenlenen adımlar **Romberg yöntemi**ni (Romberg's method) verir:
$$ R(k, 0) = T_{2^k}(f) , \qquad R(k, j) = R(k, j-1) + \frac{R(k, j-1) - R(k-1, j-1)}{4^j - 1} \quad (1 \le j \le k) . $$ {#eq:num-romberg}
$j = 1$ sütunu Simpson kuralıdır ve $j$ sütunu $c_j h^{2j}$ terimini yok eder.

::: algorithm alg:romberg (Romberg yöntemi)
1. girdi: $f$, bir $[a, b]$ aralığı ve satır sayısı $m$
2. $h = b - a$ ve $R(0, 0) = h (f(a) + f(b))/2$ olsun
3. $k = 1, \ldots, m$ için:
4. | $h = h/2$ ve $R(k, 0) = R(k-1, 0)/2 + h \sum f(a + ih)$ olsun; toplam $0 < i < 2^k$ olan tek $i$ sayıları üzerindendir
5. | $j = 1, \ldots, k$ için:
6. | | $R(k, j) = R(k, j-1) + (R(k, j-1) - R(k-1, j-1))/(4^j - 1)$ olsun
7. $R$ tablosunu döndürün
:::

::: lean alg:romberg
:::

Algoritmanın 4. satırı $T_{2^{k-1}}$ değerlerini yeniden kullanır, bu yüzden her satır yalnızca orta noktalardaki yeni $f$ değerlerinin maliyetini taşır.

```go file=examples/N1/quadrature/quadrature.go region=romberg
R := make([][]float64, m+1)
h := b - a
R[0] = []float64{h * (f(a) + f(b)) / 2}
for k := 1; k <= m; k++ {
    h /= 2
    mid := 0.0 // the new points a + h, a + 3h, ..., b - h
    for i := 1; i < 1<<k; i += 2 {
        mid += f(a + float64(i)*h)
    }
    R[k] = make([]float64, k+1)
    R[k][0] = R[k-1][0]/2 + h*mid // T_{2n} = T_n/2 + h * (new values)
    p := 1.0
    for j := 1; j <= k; j++ {
        p *= 4
        R[k][j] = R[k][j-1] + (R[k][j-1]-R[k-1][j-1])/(p-1)
    }
}
return R
```

$\int_1^2 dx/x$ için test, $k = 0$ ile 4 arasındaki satırları yazdırır:

```text
0  0.7500000000
1  0.7083333333  0.6944444444
2  0.6970238095  0.6932539683  0.6931746032
3  0.6941218504  0.6931545307  0.6931479015  0.6931474776
4  0.6933912022  0.6931476528  0.6931471943  0.6931471831  0.6931471819
```

Son değerin hatası $1.3 \cdot 10^{-9}$'dur ve bu değer, $f$'nin $T_{16}$ için kullanılan 17 değerinden elde edilir. $T_{16}$'nın kendi hatası $2.4 \cdot 10^{-4}$'tür. @fig:num-romberg içindeki resim bir satır daha gösterir.

::: figure fig:num-romberg {fig=n1-romberg-table width=0.75}
$\int_1^2 dx/x$ için Romberg tablosu, $k = 0$ ile 5 arasındaki satırlar ve her hücredeki doğru ondalık basamak sayısı; koyu hücrelerde daha çok basamak vardır. İlk sütun yamuk kuralıdır: $T_1$ için $1.2$, $T_{32}$ için $4.2$ basamak. İkinci sütun Simpson kuralıdır. Son değer $R(5, 5)$, $f$'nin 33 değerinden $11.6$ basamak verir.
:::

Bir satır boyunca kazanç azalır: 5. satırda basamaklar $4.2, 7.5, 9.6, 10.9, 11.4, 11.6$'dır. Sonraki sütunlar, $h = 1$ olan $T_1$ gibi erken satırları kullanır ve orada $c_j h^{2j}$ terimleri küçük değildir.

::: pitfall pit:num-extrapolation (Ekstrapolasyon hatanın yasasını ister)
@eq:num-richardson, $c h^p$ terimini yalnızca hata bu biçimdeyse yok eder. $\int_0^1 \sqrt x\,dx$ için $T_n$ hatası $h^{1.5}$ gibi davranır ve 4 çarpanlı adım yanlış terimi yok eder. Bir kontrol işe yarar: $(A(h) - A(h/2))/(A(h/2) - A(h/4))$ oranları $2^p$'ye yakınsa yasa $p$ kuvvetiyle geçerlidir. Yakın değilse $p$ ile ekstrapolasyon yapmayın.
:::

::: check chk:num-richardson
1. $\int_1^2 dx/x$ için $T_1 = 0.75$ ve $T_2 = 17/24$ değerlerinden $(4T_2 - T_1)/3$ ifadesini kesir olarak hesaplayın ve $S_2$ ile karşılaştırın.
2. Bir yöntem için $A(h) = A + c h + O(h^2)$ olsun. $A(h)$ ve $A(h/2)$ değerlerinin hangi bileşiminin hatası $O(h^2)$'dir?
3. @eq:num-trapezoid-expansion kullanarak $\int_1^2 dx/x$ için düzeltilmiş $T_2 - h^2/16$ değerini ve hatasını hesaplayın.
:::
