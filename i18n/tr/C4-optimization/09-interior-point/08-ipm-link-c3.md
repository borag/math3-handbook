---
title: "Bağlantı: bir iç nokta adımının doğrusal cebiri"
source: content/C4-optimization/09-interior-point/08-ipm-link-c3.md
source_hash: "f8701a0f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:ipm-path-following ve @sec:ipm-primal-dual kısımlarındaki yöntemlerin her adımı, mertebesi $2n + m$ olan @eq:ipm-newton-system sistemini çözer ve işin neredeyse tamamı bu çözümdür. C3 böyle sistemleri çözer. Bu kısım hangi matrislerin ortaya çıktığını ve yapılarının nasıl kullanıldığını gösterir. Sonraki bölümler bu kısma bağlı değildir.

## Newton sistemi ve çözümü {#sec:ipm-link-newton-system link=C3}

### Newton sisteminin üç biçimi

@eq:ipm-newton-system sisteminin matrisi simetrik değildir ve çoğunlukla sıfırlardan oluşur. İki eleme onu küçültür. Üçüncü satır $\Delta s = X^{-1}(r_c - S \Delta x)$ verir ve $D = X S^{-1}$ ile ikinci satır, genişletilmiş sistem olan şu biçime gelir:
$$ \begin{bmatrix} -D^{-1} & A^{\mathsf T} \\ A & 0 \end{bmatrix} \begin{bmatrix} \Delta x \\ \Delta y \end{bmatrix} = \begin{bmatrix} r_d - X^{-1} r_c \\ r_p \end{bmatrix} . $$
Bu sistemin matrisi, C3'teki @eq:pcd-saddle eyer noktası sisteminin eksilisidir. Pozitif tanımlı bloğu $D^{-1}$ ve $B = -A$ alınır. Matrisin $n$ negatif ve $m$ pozitif özdeğeri vardır. Bu yüzden simetrik pivotlamalı bir $LDL^{\mathsf T}$ ayrışımı (@def:luc-ldlt, @thm:luc-bunch-kaufman-growth) ya da belirsiz matrisler için yinelemeli bir yöntem gerekir. İlk satır $\Delta x = D(A^{\mathsf T} \Delta y - r_d + X^{-1} r_c)$ verir. Bunu $A \Delta x = r_p$ içine koyarsak normal denklemleri buluruz:
$$ A D A^{\mathsf T} \Delta y = r_p - A S^{-1} (r_c - X r_d) . $$ {#eq:ipm-normal-equations}
$A D A^{\mathsf T}$ matrisi eyer noktası sisteminin Schur tümleyenidir. $A$'nın rankı $m$ ise bu matris pozitif tanımlıdır (@thm:luc-schur-spd). Bu bölümün kodu onu Cholesky yöntemiyle çarpanlarına ayırır (@def:cholesky-factorization), sonra $\Delta s$ ve $\Delta x$ değerlerini bulur:

```go file=examples/C4/interior/primaldual.go region=normal-equations
u := make([]float64, n) // S⁻¹ (rc − X rd)
for j := range u {
    u[j] = (rc[j] - x[j]*rd[j]) / s[j]
}
r := mulVec(A, u)
for i := range r {
    r[i] = rp[i] - r[i]
}
dy = newton.CholSolve(L, r) // A D Aᵀ Δy = r
ds = mulTVec(A, dy)
dx = make([]float64, n)
for j := range ds {
    ds[j] = rd[j] - ds[j]               // Δs = rd − Aᵀ Δy
    dx[j] = (rc[j] - x[j]*ds[j]) / s[j] // Δx = S⁻¹ (rc − X Δs)
}
```

### Koşullanma

Bir doğrusal programın çözümüne yaklaşırken her $j$ için $x_j \to 0$ ya da $s_j \to 0$ olur. Bu yüzden $D$'nin $x_j / s_j$ elemanları $0$'a ya da $\infty$'a gider. Diyet probleminin son adımında bu elemanlar yaklaşık $10^{-12}$ ile $10^{12}$ arasında değişir. Buna rağmen oradaki $A D A^{\mathsf T}$ matrisinin koşul sayısı yalnızca $416$'dır (`TestDiet`). $(1, 2)$ çözümü dejenere olmayan bir köşedir ve $D$'nin tam olarak $m = 3$ elemanı büyüktür: taban sütunlarına ait olanlar. Bu nedenle $A D A^{\mathsf T}$, Bölüm 5'teki tekil olmayan taban matrisi $A_B$ ile kurulan $A_B D_B A_B^{\mathsf T}$ matrisine yakındır ve koşul sayısını yalnızca büyük elemanların oranları belirler. Dejenere problemlerde matris gerçekten kötü koşullu olur. Hesaplanan $\Delta y$'nin hataları o zaman çoğunlukla zarar vermeyen yönlerde yer alır ve yöntemler uygulamada yine de yakınsar [@wright1997].

### Seyreklik ve maliyet

$A D A^{\mathsf T}$ matrisinin sıfır örüntüsü, her pozitif $D$ için $A A^{\mathsf T}$ matrisininkiyle aynıdır. Bu yüzden C3'teki dolgu azaltan sıralama ve sembolik ayrışım (@thm:spm-fill-path, @thm:spm-nested-dissection-grid) bir kez hesaplanır ve her adım yalnızca aynı örüntüyle sayısal ayrışımı yineler. $A$'nın tek bir dolu sütunu bile $A A^{\mathsf T}$ matrisini dolu yapar ve kodlar böyle sütunları ayrı işler.

Simpleks yönteminin bir pivotu, taban matrisinin ayrışımını günceller ve bunun maliyeti yeni bir ayrışımdan çok daha azdır. Bir iç nokta yönteminin adımı ise $A D A^{\mathsf T}$ matrisinin yeni bir ayrışımını ister. Simpleks yöntemi çok sayıda ucuz pivot atar, çoğu zaman $m$'nin küçük bir katı kadar. İç nokta yöntemi ise çoğu problemde $10$ ile $50$ arasında, az sayıda pahalı adım atar. Hangisinin daha hızlı olduğu Cholesky çarpanının dolgusuna bağlıdır.

::: check chk:ipm-link-c3
@fig:ipm-short-step içindeki problem için $x = (\frac12, \frac12)$, $y = -1$, $s = (2, 3)$ noktasında $\sigma = 1$ alın. $D$'yi, $A D A^{\mathsf T}$ sayısını ve @eq:ipm-normal-equations eşitliğinden adımı hesaplayın. Yeni $x_j s_j$ çarpımlarını bulun.
:::
