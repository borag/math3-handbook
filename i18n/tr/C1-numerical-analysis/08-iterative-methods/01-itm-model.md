---
title: Model problem
source: content/C1-numerical-analysis/08-iterative-methods/01-itm-model.md
source_hash: "0702809a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uzunluğu 1 olan, iki ucundan sabitlenmiş ve $f(x)$ yükü altındaki bir teli düşünün. Yer değiştirmesi $u$, $(0, 1)$ üzerinde $-u'' = f$ denklemini ve $u(0) = u(1) = 0$ koşulunu sağlar. Aralığın içine $h = 1/(m + 1)$ olacak şekilde $m$ nokta koyun: $x_j = jh$. Sonra $u''(x_j)$ yerine Bölüm 6'daki ikinci merkezi farkı yazın. Bilinmeyenler $u_j \approx u(x_j)$, şu $m$ denklemi sağlar:
$$ \frac{-u_{j - 1} + 2 u_j - u_{j + 1}}{h^{2}} = f(x_j) , \qquad j = 1, \dots, m , \qquad u_0 = u_{m + 1} = 0 . $$ {#eq:itm-1d}
@prop:qdr-central-error gereğince bu denklemler $h^{2}$ mertebesinde doğrudur. Bir boyutta Bölüm 7'deki Thomas algoritması bu denklemleri $8m$ flop ile çözer. İki ve üç boyutta sistemler çok daha zordur.

## Ayrık Laplasyen

Birim karede, sınırda $u = 0$ olmak üzere $-\Delta u = -u_{xx} - u_{yy} = f$ Poisson denklemi, yük altındaki bir zarı ya da ısıtılan bir plakanın kararlı sıcaklığını anlatır. $1 \le i, j \le m$ için $(jh, ih)$ ızgara noktalarını ve her yönde merkezi farkı kullanın.

::: definition def:itm-discrete-laplacian (Ayrık Laplasyen)
$m \ge 1$ ve $h = 1/(m + 1)$ olsun. Bir boyutlu **ayrık Laplasyen** (discrete Laplacian), $m \times m$ boyutlu şu matristir:
$$ A_1 = \frac{1}{h^{2}} \begin{pmatrix} 2 & -1 & & \\ -1 & 2 & \ddots & \\ & \ddots & \ddots & -1 \\ & & -1 & 2 \end{pmatrix} . $$
İki boyutlu ayrık Laplasyen, $1 \le i, j \le m$ için $u_{ij}$ ızgara değerlerini şuna götüren, mertebesi $n = m^{2}$ olan $A_2$ matrisidir:
$$ (A_2 u)_{ij} = \frac{4 u_{ij} - u_{i - 1, j} - u_{i + 1, j} - u_{i, j - 1} - u_{i, j + 1}}{h^{2}} , $$ {#eq:itm-five-point}
burada $i$ ya da $j$ 0 veya $m + 1$ ise $u_{ij} = 0$ alınır. $f_{ij} = f(jh, ih)$ olmak üzere $A_2 u = f$ sistemine bu bölümde [model problem]{.idx} denir.
:::

@eq:itm-five-point formülüne beş noktalı [şablon]{.idx} denir: noktada ağırlık 4, dört komşuda $-1$. Bilinmeyenleri satır satır numaralandırırsak, yani $u_{ij}$ yerini $(i - 1) m + j$ konumuna koyarsak, $A_2$ blok üç köşegenli olur:
$$ A_2 = \frac{1}{h^{2}} \begin{pmatrix} T & -I & & \\ -I & T & \ddots & \\ & \ddots & \ddots & -I \\ & & -I & T \end{pmatrix} , \qquad T = \begin{pmatrix} 4 & -1 & & \\ -1 & 4 & \ddots & \\ & \ddots & \ddots & -1 \\ & & -1 & 4 \end{pmatrix} , $$
burada $m$ tane mertebesi $m$ olan blok vardır. @fig:itm-laplacian şablonu ve $m = 4$ için deseni gösterir. Bölüm 7'nin diliyle $A_2$, bant genişlikleri $p = q = m$ olan bir bant matristir ve her satırında en çok beş sıfırdan farklı eleman vardır.

::: figure fig:itm-laplacian {fig=c1-itm-laplacian width=0.85}
(a) @eq:itm-five-point formülünün beş noktalı şablonu. (b) $m = 4$ için satır satır numaralandırılmış $h^{2} A_2$ matrisinin sıfırdan farklı eleman deseni: köşegen (vurgulu) 4'tür, işaretli diğer elemanlar $-1$'dir ve çizgiler $4 \times 4$ blokları ayırır.
:::

Yinelemeli bir yöntemin matrise dizi olarak ihtiyacı yoktur. $y = A_2 x$ değerini hesaplayan bir fonksiyon yeterlidir. `Grid` tipinin Go metodu `Apply`, şablonu doğrudan ızgaradan okur:

```go file=examples/C1/iterative/iterative.go region=laplacian-2d
for i := 0; i < m; i++ {
    for j := 0; j < m; j++ {
        k := i*m + j
        v := 4 * x[k]
        if i > 0 {
            v -= x[k-m] // the neighbour below
        }
        if i < m-1 {
            v -= x[k+m] // the neighbour above
        }
        if j > 0 {
            v -= x[k-1] // the neighbour on the left
        }
        if j < m-1 {
            v -= x[k+1] // the neighbour on the right
        }
        y[k] = s * v
    }
}
```

Örnek: $m = 1000$ için model problemin $n = 10^{6}$ bilinmeyeni vardır. Bir çarpım yaklaşık $6n = 6 \cdot 10^{6}$ flop tutar ve iki vektörün ötesinde bellek gerektirmez.

Karşı örnek: $\frac{1}{h^{2}} \operatorname{tridiag}(-1, 2, -1)$ matrisine iki köşede $-1$ eklenirse periyodik bir tele ait matris elde edilir. Bu matris, @def:itm-discrete-laplacian anlamında bir ayrık Laplasyen değildir. Tekildir: her satırın toplamı 0'dır, bu yüzden birlerden oluşan vektör çekirdeğindedir.

## Özdeğerler ve özvektörler

Model problem, özdeğerlerini kapalı biçimde bildiğimiz az sayıdaki büyük matristen biridir.

::: proposition prop:itm-laplacian-eigen (Ayrık Laplasyenin özdeğerleri)
$h = 1/(m + 1)$ olsun.

1. $k = 1, \dots, m$ için elemanları $(v_k)_j = \sin(jk\pi h)$ olan $v_k$ vektörü, $A_1$'in $\lambda_k = \frac{4}{h^{2}} \sin^{2} \frac{k\pi h}{2}$ özdeğerine ait bir özvektördür. Özdeğerlerin hepsi bunlardır ve $0 < \lambda_1 < \dots < \lambda_m$.
2. $1 \le k, l \le m$ için değerleri $\sin(jk\pi h) \sin(il\pi h)$ olan $v_{kl}$ ızgara fonksiyonu, $A_2$'nin $\lambda_k + \lambda_l$ özdeğerine ait bir özvektördür. $A_2$'nin özdeğerlerinin hepsi bunlardır.
3. $A_1$ ve $A_2$ simetrik pozitif tanımlıdır ve ikisinin de koşul sayısı $\kappa_2 = \cot^{2} \frac{\pi h}{2}$'dir. Dolayısıyla $h \to 0$ iken $\kappa_2 \approx \frac{4}{\pi^{2} h^{2}}$ olur.
:::

::: proof
1. $\theta = k\pi h$ alın. $\sin((j - 1)\theta) + \sin((j + 1)\theta) = 2 \sin(j\theta) \cos\theta$ özdeşliği şunu verir:
$$ -\sin((j - 1)\theta) + 2 \sin(j\theta) - \sin((j + 1)\theta) = (2 - 2\cos\theta) \sin(j\theta) = 4 \sin^{2} \tfrac{\theta}{2} \, \sin(j\theta) . $$
$j = 1$ için ilk terim $\sin 0 = 0$'dır ve $j = m$ için son terim $\sin((m + 1)k\pi h) = \sin(k\pi) = 0$'dır. Böylece bu özdeşlik, $A_1$'in yalnızca iki elemanı olan ilk ve son satır dahil her $j$ için $h^{2} A_1 v_k = 4 \sin^{2}(\theta/2) v_k$ eşitliğinin $j$. satırıdır. $(v_k)_1 = \sin(k\pi h) > 0$ olduğundan $v_k$ sıfır değildir. $k\pi h/2$ açıları $(0, \pi/2)$ içindedir ve orada $\sin^{2}$ artandır. Bu yüzden $m$ özdeğer farklı ve pozitiftir ve $m \times m$ boyutlu $A_1$ matrisinin özdeğerlerinin hepsidir.

2. Beş noktalı formül, $j$ yönündeki (ızgaranın bir satırı boyunca) ve $i$ yönündeki (bir sütunu boyunca) bir boyutlu formüllerin toplamıdır: $(A_2 u)_{ij} = h^{-2}(2u_{ij} - u_{i, j - 1} - u_{i, j + 1}) + h^{-2}(2u_{ij} - u_{i - 1, j} - u_{i + 1, j})$. $u = v_{kl}$ için birinci kısım, $i$ sabitken $j$ yönüne uygulanan madde 1 gereğince $\lambda_k v_{kl}$'dir, ikinci kısım ise $\lambda_l v_{kl}$'dir. $m^{2}$ tane $v_{kl}$ vektörü ortogonaldir, çünkü $v_k$ vektörleri simetrik $A_1$ matrisinin farklı özdeğerlerine ait özvektörlerdir ve $v_{kl}$, $j$ yönünde $v_k$ ile $i$ yönünde $v_l$'nin çarpımıdır. Dolayısıyla $\mathbb{R}^{n}$ için bir taban oluştururlar ve başka özdeğer yoktur.

3. İki matris de pozitif özdeğerli simetrik matrislerdir, yani pozitif tanımlıdır ve $\kappa_2$ en büyük özdeğerin en küçüğe oranıdır. $A_1$ için bu oran $\sin^{2}(m\pi h/2) / \sin^{2}(\pi h/2)$'dir. $m\pi h/2 = \pi/2 - \pi h/2$ olduğundan pay $\cos^{2}(\pi h/2)$ olur ve bölüm $\cot^{2}(\pi h/2)$'dir. $A_2$ için bölüm $2\lambda_m / 2\lambda_1$ olup aynı sayıdır. Son olarak küçük $x$ için $\cot x \approx 1/x$'tir.
:::

@fig:itm-eigenvectors, $m = 7$ için üç özvektörü gösterir. Küçük $k$ değerli düzgün vektörlerin özdeğerleri küçüktür. $k = m$ olan vektör her noktadan sonrakine işaret değiştirir ve en büyük özdeğere sahiptir. Bölüm 5'in diliyle özvektörler ayrık sinüs dalgalarıdır ve $k$ indisi bir frekanstır.

::: figure fig:itm-eigenvectors {fig=c1-itm-eigenvectors width=0.95}
$m = 7$, $h = 1/8$ için $A_1$'in $v_1$, $v_2$ ve $v_7$ özvektörleri: ızgara değerleri (vurgulu) $\sin(k\pi x)$ eğrileri üzerinde durur, içi boş noktalar 0 olan sınır değerleridir. Her panelin altında $\lambda_k h^{2} = 4 \sin^{2}(k\pi/16)$ yazılıdır. Düzgün vektörün özdeğeri en küçüktür, noktadan noktaya zikzak çizen vektörün özdeğeri en büyüktür.
:::

Örnek: baştaki ızgara için $m = 64$ ve $h = 1/65$'tir. $A_2$'nin en küçük özdeğeri $\frac{8}{h^{2}} \sin^{2} \frac{\pi h}{2} \approx 2\pi^{2} \approx 19.7$, en büyüğü yaklaşık $8/h^{2} \approx 33\,800$ ve $\kappa_2 = \cot^{2}(\pi/130) \approx 1712$'dir. $m = 1000$ için $\kappa_2 \approx 4 \cdot 10^{5}$ olur. Koşul sayısı $h^{-2}$ gibi büyür: $h$'yi yarıya indirmek onu 4 ile çarpar.

::: pitfall pit:itm-not-near-singular
Büyük koşul sayısı, $A_2$'nin tekile yakın olduğu anlamına gelmez. En küçük özdeğer 0'a değil $2\pi^{2}$'ye yaklaşır. $\kappa$'nın büyümesi en büyük özdeğer $8/h^{2}$'den gelir. Bu özdeğer, diferansiyel denklemin ilgilenmediği zikzak vektörlere aittir. Yine de bu özdeğerler, aşağıdaki basit yinelemelerin hızını belirler.
:::

## Neden yok etme değil?

Bant genişliği $p$ olan bir matriste bant Cholesky yaklaşık $n p^{2}$ flop tutar ve çarpan bandı doldurur (@prop:dls-band-lu, @fig:dls-laplacian-fill). İki boyutta $p = m = n^{1/2}$ olur: çarpanın $n^{3/2}$ elemanı vardır ve $n^{2}$ flop tutar. $m = 1000$ için bu, 8 gigabayt ve $10^{12}$ flop demektir. Üç boyutta bant genişliği $m^{2} = n^{2/3}$ olur, çarpanın $n^{5/3}$ elemanı vardır ve $n^{7/3}$ flop tutar. Daha iyi sıralamalar dolguyu azaltır ama ortadan kaldırmaz.

Yinelemeli bir yöntem, uzunluğu $n$ olan birkaç vektör saklar ve adım başına yaklaşık $10n$ flop yapar. Bu bölümün geri kalanı adım sayısı hakkındadır.

::: check chk:itm-model
1. $m = 100$ için $A_2$'nin kaç bilinmeyeni ve sıfırdan farklı kaç elemanı vardır?
2. $m = 1$ için $A_1$ ve $A_2$ nedir ve özdeğerleri nelerdir?
3. $h$ 10'a bölündüğünde $\kappa_2(A_2)$ yaklaşık kaç kat büyür?
:::
