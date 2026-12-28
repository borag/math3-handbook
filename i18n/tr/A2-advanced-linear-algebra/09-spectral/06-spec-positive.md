---
title: Pozitif operatörler ve karekökler
source: content/A2-advanced-linear-algebra/09-spectral/06-spec-positive.md
source_hash: "26dd4e88"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $z$ karmaşık sayısı ancak ve ancak bir $w$ için $z = \overline{w}w$ ise gerçektir ve en az 0'dır. O zaman $z$'nin en az 0 olan tek bir karekökü vardır. $R^*R$ biçimindeki operatörler bu sayıların yerini tutar. A1'de bunlarla [[positive-semidefinite|pozitif yarı tanımlı]] matrisler olarak karşılaştık.

## Pozitif operatörler

::: definition def:spec-positive-operator (Pozitif operatör)
Sonlu boyutlu bir iç çarpım uzayı üzerinde, öz-eşlenik olan ve her $v$ vektörü için $\langle v, Tv \rangle \ge 0$ koşulunu sağlayan bir $T$ operatörüne **pozitif operatör** (positive operator) denir. Ayrıca her $v \neq 0$ için $\langle v, Tv \rangle > 0$ ise [pozitif tanımlı]{.idx} olur.
:::

::: lean def:spec-positive-operator
:::

Karmaşık bir uzayda $T = T^*$ koşulu kendiliğinden sağlanır: her $\langle v, Tv \rangle$ gerçekse, @thm:cip-self-adjoint-real gereğince $T$ öz-eşleniktir. Gerçek bir uzayda bu koşul gereklidir, çünkü çeyrek dönüşte her $v$ için $\langle v, Rv \rangle = 0$ olur. Pozitif operatör, A1'in pozitif yarı tanımlı dediği şeydir. Birçok kitap burada da “pozitif yarı tanımlı” der ve “pozitif” sözünü pozitif tanımlı için saklar.

::: definition def:spec-square-root (Karekök)
Bir $T$ operatörü için $R^2 = T$ eşitliğini sağlayan her $R$ operatörüne **operatörün karekökü** (square root) denir: $R$, $T$'nin bir kareköküdür.
:::

::: lean def:spec-square-root
:::

::: theorem thm:spec-square-root (Pozitif operatörler ve karekökler) {lean="none: this library has only three of the steps, not the existence and uniqueness of the positive square root"}
$T$, sonlu boyutlu bir $V$ iç çarpım uzayı üzerinde öz-eşlenik bir operatör olsun. Şunlar denktir:

1. $T$ pozitiftir;
2. $T$'nin her özdeğeri en az 0'dır;
3. $T$'nin pozitif bir karekökü vardır;
4. $V$ üzerinde bir $R$ operatörü için $T = R^*R$ olur.

Bir pozitif operatörün tek bir pozitif karekökü vardır; bu karekök $\sqrt{T}$ ile yazılır.
:::

::: proof
Madde 1 madde 2'yi verir: $v \neq 0$ için $Tv = \lambda v$ ise $\lambda\lVert v \rVert^2 = \langle v, Tv \rangle \ge 0$ olur. Madde 2 madde 3'ü verir: @eq:spec-decomposition içindeki gibi $T = \sum_k \lambda_kP_k$ yazın ve $R = \sum_k \sqrt{\lambda_k}\,P_k$ alın. O zaman $R$ öz-eşleniktir, $R^2 = \sum_k \lambda_kP_k = T$ olur ve $\langle v, Rv \rangle = \sum_k \sqrt{\lambda_k}\,\lVert P_kv \rVert^2 \ge 0$ bulunur. Madde 3 madde 4'ü verir: $R^2 = T$ olan pozitif bir $R$ için $R^* = R$ olur, dolayısıyla $T = R^*R$ olur. Madde 4 madde 1'i verir: $(R^*R)^* = R^*R$ ve $\langle v, R^*Rv \rangle = \lVert Rv \rVert^2 \ge 0$ olur.

Teklik için, $T$'nin herhangi bir pozitif karekökü $R$ olsun ve spektral ayrışımı $R = \sum_j \mu_jQ_j$ olsun. Burada $\mu_j \ge 0$ sayıları farklıdır. O zaman $T = R^2 = \sum_j \mu_j^2Q_j$ olur. $\mu_j^2$ sayıları da farklıdır, bu yüzden bu, $T$'nin spektral ayrışımıdır. Böylece $Q_j$ operatörleri, $T$'nin özuzaylarına yapılan $P_k$ izdüşümleridir ve $\mu_j$, karşılık gelen özdeğerin kareköküdür. Demek ki $R = \sum_k \sqrt{\lambda_k}\,P_k$ olur; bu, ispatın ilk paragrafındaki operatördür.
:::

İspat yöntemi verir: spektral ayrışımı bulun ve özdeğerlerin karekökünü alın. $R^*R$ pozitif operatörü ancak ve ancak $R$ birebir ise pozitif tanımlıdır, çünkü $\langle v, R^*Rv \rangle = \lVert Rv \rVert^2$ olur.

::: example ex:spec-square-root (Mertebesi 2 olan bir matrisin karekökleri)
$P = \begin{pmatrix} 5 & 4 \\ 4 & 5 \end{pmatrix}$ olsun. Özdeğerleri $(1, 1)$ üzerinde 9 ve $(1, -1)$ üzerinde 1'dir. Dolayısıyla $P = 9P_1 + P_2$ olur; burada $P_1 = \frac12\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$ ve $P_2 = \frac12\begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix}$ alınır. Böylece
$$ \sqrt{P} = 3P_1 + P_2 = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} . $$
Başka karekökler de vardır. $\pm3P_1 \pm P_2$ seçimleri dört öz-eşlenik karekök verir. Bunların arasında $-1$ özdeğerine sahip olan $3P_1 - P_2 = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$ da bulunur. Dördünden yalnızca biri pozitiftir.
:::

@fig:spec-square-root içindeki resim, $P$ ile $\sqrt{P}$'nin birim çember üzerindeki etkisini çizer.

::: figure fig:spec-square-root {fig=a2-spec-square-root width=0.6}
Birim çember (gri), onun $R = \sqrt{P} = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ altındaki görüntüsü (renkli) ve $P = R^2 = \begin{pmatrix} 5 & 4 \\ 4 & 5 \end{pmatrix}$ altındaki görüntüsü (siyah). $(1, 1)$ özdoğrusu boyunca üç eğri 1, 3 ve 9 uzaklıklarına ulaşır. Öbür özdoğru boyunca üçü de 1'e ulaşır.
:::

Mertebesi 2 olan $I$ matrisi, pozitif olmayan bir karekökün tek olmaktan çok uzak olabileceğini gösterir. 0'dan geçen bir doğruya göre her $R$ yansıması için $R^2 = I$ olur, dolayısıyla $I$'nın sonsuz sayıda öz-eşlenik karekökü vardır. Pozitif olan tek karekökü $I$'dır.

## Karekökün hesaplanması

`normal` paketinin `Sqrt` Go fonksiyonu ispatı izler. Jacobi yöntemiyle özdeğerleri ve özvektörlerden oluşan bir ortonormal tabanı bulur, sonra $\sqrt{\lambda_k}\,u_ku_k^*$ terimlerini toplar.

```go file=examples/A2/normal/normal.go region=sqrt
r := cmat.Zero(n, n) // r = V diag(sqrt(lambda_k)) V^*
for k, x := range vals {
    if x < -tol*scale {
        return nil, ErrNotPositive
    }
    s := complex(math.Sqrt(math.Max(x, 0)), 0)
    for i := 0; i < n; i++ {
        for j := 0; j < n; j++ {
            r[i][j] += s * v[i][k] * cmplx.Conj(v[j][k])
        }
    }
}
```

Negatif özdeğeri olan bir Hermitsel matris hata verir. Testler @ex:spec-square-root örneğini ve tersinir olmayan rastgele bir pozitif matrisi kontrol eder.

Olasılıkta, bir rastgele vektörün kovaryans matrisi $\Sigma$ pozitiftir (P1, Bölüm 7). $Z$'nin bileşenleri bağımsız standart normal ise $X = \sqrt{\Sigma}\,Z$ vektörünün kovaryans matrisi $\sqrt{\Sigma}\,I\,\sqrt{\Sigma} = \Sigma$ olur. Her $\Sigma = LL^*$ çarpanı $X = LZ$ ile aynı biçimde işe yarar ve bunların arasında hesaplaması en ucuz olan, A1'deki Cholesky çarpanıdır.

::: check chk:spec-positive
Bu matrislerden hangileri pozitiftir? $\begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$, $\begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$, $\begin{pmatrix} 1 & i \\ -i & 1 \end{pmatrix}$, $\begin{pmatrix} 0 & 0 \\ 0 & -1 \end{pmatrix}$.
:::
