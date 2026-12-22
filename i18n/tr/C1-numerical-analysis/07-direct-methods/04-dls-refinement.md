---
title: Yinelemeli iyileştirme
source: content/C1-numerical-analysis/07-direct-methods/04-dls-refinement.md
source_hash: "73b1e860"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sistem için hesaplanan $\hat{x}$ çözümünün bir $e = \hat{x} - x$ hatası vardır ve bu hata kendi başına bir doğrusal denklem sistemini çözer: $Ae = A\hat{x} - b = -r$. Burada $r = b - A\hat{x}$ artıktır. $A$'nın ayrışım çarpanları elimizde olduğundan bir düzeltme yalnızca $O(n^{2})$ flop tutar. $Ad = r$ sistemini çözün ve $\hat{x}$ yerine $\hat{x} + d$ alın. Her şey kesin olsaydı tek adım $x$'i verirdi. Kayan noktalı aritmetikte soru, adımın ne kadar kazandırdığıdır ve cevap artığın duyarlığına bağlıdır.

## Yöntem

::: definition def:dls-refinement (Yinelemeli iyileştirme)
$\hat{L} \hat{U} \approx PA$ hesaplanmış çarpanlar ve $x_0$, $Ax = b$ sisteminin hesaplanmış bir çözümü olsun. Her $k = 0, 1, 2, \dots$ için aşağıdaki adımları tekrarlayan yönteme **yinelemeli iyileştirme** (iterative refinement) denir:

1. $r_k = b - A x_k$ artığını hesaplayın;
2. $A d_k = r_k$ sistemini $\hat{L}$ ve $\hat{U}$ çarpanlarıyla çözün;
3. $x_{k + 1} = x_k + d_k$ alın.
:::

::: lean def:dls-refinement
:::

Go fonksiyonu `Refine` içinde bir adım aşağıdaki döngüdür. `extra` bayrağı artığı seçer: `Residual` onu çalışma duyarlığında hesaplar, `Residual2` ise birleşik çarpma-toplama ve hatasız bir toplamla hesaplar, böylece çalışma duyarlığının yaklaşık iki katı kadar doğru olur.

```go file=examples/C1/linsys/linsys.go region=refine
for i := 0; i < n; i++ { // r = b - Ax
    if extra {
        r[i] = Residual2(A[i], x, b[i])
    } else {
        r[i] = Residual(A[i], x, b[i])
    }
}
d := f.Solve(r) // solve Ad = r with the old factors
for i := range x {
    x[i] += d[i]
}
```

Artık, tehlikeli adımdır. Elemanları birbirine çok yakın $b_i$ ve $(A x_k)_i$ sayılarının farklarıdır. Bu yüzden çalışma duyarlığında mutlak hatası $u (\lvert b \rvert + \lvert A \rvert \lvert x_k \rvert)$ büyüklüğündedir ve bu, artığın kendisi kadar büyük olabilir.

## Yakınsama

Aşağıdaki teorem iki hata kaynağını ayırır: eski çarpanlarla yapılan çözüm ve artık.

::: theorem thm:dls-refinement (Yinelemeli iyileştirmenin yakınsaması)
Hesaplanan düzeltmenin $(A + E_k) d_k = r_k + f_k$ eşitliğini sağladığını varsayın. Burada $r_k = b - A x_k$ kesin artıktır ve $x_{k + 1} = x_k + d_k$ güncellemesi kesindir. $\lVert \cdot \rVert$ bir operatör normu olsun ve her $k$ için $\lVert A^{-1} E_k \rVert \le \eta < \frac{1}{2}$ ve $\lVert A^{-1} f_k \rVert \le \varphi$ olsun. O zaman $e_k = x_k - x$ hataları şunu sağlar:
$$ \lVert e_{k + 1} \rVert \le \frac{\eta}{1 - \eta} \lVert e_k \rVert + \frac{\varphi}{1 - \eta} , \qquad \limsup_{k \to \infty} \lVert e_k \rVert \le \frac{\varphi}{1 - 2\eta} . $$ {#eq:dls-refinement}
:::

::: proof
$F = A^{-1} E_k$ alalım. $\lVert F \rVert < 1$ olduğundan, Neumann serisine göre $I + F$ matrisi tersinirdir ve $\lVert (I + F)^{-1} \rVert \le 1/(1 - \eta)$ olur. Ayrıca $A + E_k = A(I + F)$ eşitliği vardır. $r_k = -A e_k$ olduğundan,
$$ e_{k + 1} = e_k + d_k = (A + E_k)^{-1} \bigl( (A + E_k) e_k - A e_k + f_k \bigr) = (I + F)^{-1} A^{-1} (E_k e_k + f_k) . $$
Norm alalım: $\lVert e_{k + 1} \rVert \le (\eta \lVert e_k \rVert + \varphi)/(1 - \eta)$. $\eta < \frac{1}{2}$ olduğundan $c = \eta/(1 - \eta)$ çarpanı 1'den küçüktür. Tümevarımla $\lVert e_k \rVert \le c^{k} \lVert e_0 \rVert + \frac{\varphi}{1 - \eta}(1 + c + \dots + c^{k - 1})$ bulunur ve toplam $\frac{\varphi}{1 - \eta} \cdot \frac{1}{1 - c} = \frac{\varphi}{1 - 2\eta}$ değerine yaklaşır.
:::

::: lean thm:dls-refinement
:::

Şimdi büyüklükleri yerine koyalım. @thm:dls-wilkinson gereğince $E_k$, bir çözümün geri hatasıdır, dolayısıyla $\eta \approx \kappa(A) \gamma_{3n} n^{2} \rho_n$ olur. $\eta < \frac{1}{2}$ koşulu, $A$'nın duyarlık için fazla kötü koşullu olmamasını ister. $f_k$ terimi artığın hatasıdır.

- Artık çalışma duyarlığında hesaplanırsa $\lVert A^{-1} f_k \rVert \lesssim u \lVert \lvert A^{-1} \rvert (\lvert b \rvert + \lvert A \rvert \lvert x_k \rvert) \rVert$ olur ve bu, $\kappa(A) u \lVert x \rVert$ büyüklüğündedir. Limit ilk çözümden daha iyi değildir: ileri hata $\kappa u$ düzeyinde kalır.
- Artık iki katı duyarlıkta hesaplanırsa $f_k$, $r_k$'nın çalışma duyarlığına yuvarlanması ile $\kappa u^{2}$ mertebesinde bir hatanın toplamıdır. Yuvarlama $u \lvert r_k \rvert = u \lvert A e_k \rvert$ olup $\eta$ terimine aittir. Böylece $\varphi$, $\kappa(A) u^{2} \lVert x \rVert$ mertebesindedir ve güncellemenin yuvarlanmasıyla birlikte limit $u \lVert x \rVert$ mertebesinde olur: çözüm çalışma duyarlığında doğrudur [@moler1967].

Örnek: @fig:dls-refinement, @sec:dls-backward içindeki $H_8$ üzerinde iki tür iyileştirmeyi de çalıştırır. Artık çalışma duyarlığında hesaplanınca hata $10^{-8}$ düzeyinde gezinir. İki katı duyarlıkta hesaplanan artık ise iki adımda yuvarlanmış kesin çözümü verir. Her adım, artık için $2n^{2}$ flop ve çözüm için $2n^{2}$ flop tutar. Bu, ayrışımın $\frac{2}{3} n^{3}$ flopunun yanında küçüktür.

::: figure fig:dls-refinement {fig=c1-dls-refinement width=0.85}
Sekizinci mertebeden Hilbert matrisinde iyileştirmenin bağıl hatası. Burada $b$ birlerden oluşan vektördür ve $\kappa_2 \approx 1.5 \cdot 10^{10}$'dur. Hata $k$ adımına karşı, 10'un kuvvetleri ölçeğinde gösterilmiştir. Her iki çalıştırma da kısmi pivotlamalı LU'nun $1.0 \cdot 10^{-8}$ hatasıyla başlar. Artık çalışma duyarlığında hesaplanınca (siyah) hata $10^{-8}$ ile $10^{-7}$ arasında kalır. Artık iki katı duyarlıkta hesaplanınca (vurgulu) hata bir adımdan sonra $1.3 \cdot 10^{-16}$, iki adımdan sonra 0 olur: her eleman doğru yuvarlanmış çözümdür.
:::

Çalışma duyarlığındaki iyileştirme yine de yararlıdır. İleri hatayı iyileştirmez ama bileşen bazında geri hatası kötü olan bir çözümü, geri hatası $u$ mertebesinde olan bir çözüme dönüştürebilir. Genellikle bir adım yeter [@higham2002, Bölüm 12]. Bu, eleman eleman geriye doğru kararlı olmayan çözücüler için önemlidir. Kötü pivot seçen bir yok etme yöntemi buna örnektir.

Teorem öbür yönde de işler. $A$ düşük bir duyarlıkta ayrıştırılabilir. Bu, hızlı tek ya da yarım duyarlık sunan donanımda ucuzdur. Sonra artıklar çift duyarlıkta hesaplanarak iyileştirme yapılır. O zaman $\eta$, $\kappa(A) u_{\text{low}}$ büyüklüğündedir ve $\kappa(A) u_{\text{low}}$ değeri $\frac{1}{2}$'nin epey altında kaldıkça yöntem çift duyarlıklı bir çözüme yakınsar [@higham2002, Bölüm 12].

Karşı örnek: on ikinci mertebeden Hilbert matrisi için $\kappa_2 \approx 1.7 \cdot 10^{16}$ ve $\kappa u > 1$'dir. O zaman $\eta$ küçük değildir, hesaplanan düzeltmelerin hiç doğru basamağı olmayabilir ve iyileştirme hiç yakınsamayabilir.

::: pitfall pit:dls-refinement
Artığı çarpanlarla aynı duyarlıkta hesaplayan iyileştirme, kaç adım atılırsa atılsın daha fazla doğru basamak vermez. Basamak kazanmak için artığın çarpanlardan daha doğru hesaplanması gerekir.
:::

::: check chk:dls-refinement
1. İyileştirmenin bir adımı neden yalnızca $O(n^{2})$ flop tutar?
2. @thm:dls-refinement içinde $\eta = \frac{1}{4}$ ve $\varphi = 10^{-16}$ ise hatanın limiti nedir?
3. $\kappa(A) u \ge 1$ olduğunda iyileştirme neden yardımcı olamaz?
:::
