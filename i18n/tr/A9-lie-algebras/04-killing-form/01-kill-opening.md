---
title: "İzlerden gelen bir form"
source: content/A9-lie-algebras/04-killing-form/01-kill-opening.md
source_hash: "063af171"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## $\mathfrak{sl}_2$ üzerindeki form

Bir $k$ cismi üzerindeki $\mathfrak{sl}_2$'de, $[h, e] = 2e$, $[h, f] = -2f$ ve $[e, f] = h$ olan $e = E_{12}$, $h = E_{11} - E_{22}$, $f = E_{21}$ tabanını kullanırız. Bu tabanda, bu sırayla, $\operatorname{ad} x$'in $j$. sütunu $x$'in $j$. taban vektörüyle parantezini tutar:
$$ \operatorname{ad} e = \begin{bmatrix} 0 & -2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}, \qquad \operatorname{ad} h = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -2 \end{bmatrix}, \qquad \operatorname{ad} f = \begin{bmatrix} 0 & 0 & 0 \\ -1 & 0 & 0 \\ 0 & 2 & 0 \end{bmatrix} . $$
$\kappa(x, y) = \operatorname{tr}(\operatorname{ad} x \operatorname{ad} y)$ koyun. İz doğrusaldır ve $\operatorname{tr}(ab) = \operatorname{tr}(ba)$'dır, dolayısıyla $\kappa$ simetrik bir çift doğrusal formdur. Şunları buluruz:
$$ \operatorname{ad} e \operatorname{ad} f = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 0 \end{bmatrix}, \qquad (\operatorname{ad} h)^2 = \begin{bmatrix} 4 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 4 \end{bmatrix} . $$
Demek ki $\kappa(e, f) = 4$ ve $\kappa(h, h) = 8$'dir. $(\operatorname{ad} e)^2$, $(\operatorname{ad} f)^2$, $\operatorname{ad} e \operatorname{ad} h$ ve $\operatorname{ad} h \operatorname{ad} f$ çarpımlarının köşegeni sıfırdır, dolayısıyla öteki değerler $0$'dır. $\kappa$'nın matrisi @fig:kill-opening içindeki matristir ve determinantı $-4 \cdot 8 \cdot 4 = -128$'dir.

$2 \times 2$ matrislerin kendileri ikinci bir form, $\operatorname{tr}(xy)$'yi verir. Bu form için $\operatorname{tr}(ef) = 1$ ve $\operatorname{tr}(h^2) = 2$'dir ve taban üzerindeki öteki değerleri $0$'dır. Demek ki $\mathfrak{sl}_2$'nin tamamında $\kappa(x, y) = 4\operatorname{tr}(xy)$'dir.

## Çözülebilir cebirler üzerinde aynı form

::: example ex:kill-b2 ($\mathfrak{b}_2$ üzerindeki form)
$\mathfrak{b}_2$'nin, bir $k$ cismi üzerindeki tabanı $E_{11}$, $E_{22}$, $E_{12}$ olsun. $x = x_{11}E_{11} + x_{22}E_{22} + x_{12}E_{12}$ için
$$ [x, E_{11}] = -x_{12}E_{12}, \qquad [x, E_{22}] = x_{12}E_{12}, \qquad [x, E_{12}] = (x_{11} - x_{22})E_{12} . $$
Demek ki $\operatorname{ad} x$'in görüntüsü $E_{12}$'nin gerdiği doğrunun içindedir ve $\operatorname{ad} x \operatorname{ad} y$, $E_{12}$'yi $(x_{11} - x_{22})(y_{11} - y_{22})$ ile çarpar. Bu sayı izdir:
$$ \kappa(x, y) = (x_{11} - x_{22})(y_{11} - y_{22}) . $$
$\kappa$'nın matrisinin rankı $1$'dir. Radikali (@def:form-nondegenerate), $I$ ve $E_{12}$'nin gerdiği $x_{11} = x_{22}$ düzlemidir (@fig:kill-b2).
:::

::: figure fig:kill-b2 {fig=a9-kill-b2 width=0.8}
Solda: $\kappa$'nın $\mathfrak{b}_2$ üzerinde $E_{11}$, $E_{22}$, $E_{12}$ tabanındaki, sıfırdan farklı dört elemanı olan matrisi. Sağda: $x_{11}$ ve $x_{22}$ koordinatlarının düzlemi. Radikal olan $x_{11} = x_{22}$ doğrusu üzerinde $\kappa(x, x) = (x_{11} - x_{22})^2$, $0$'dır. İki yandaki iki ince doğrunun her birinin üzerinde $1$'dir.
:::

$x = E_{12}$, $y = E_{23}$, $z = E_{13}$ olmak üzere, $[x, y] = z$ biçiminde yalnız bir parantezi olan $\mathfrak{n}_3$ Heisenberg cebirinde her $\operatorname{ad} u$ dönüşümü cebiri $z$'nin gerdiği doğrunun içine gönderir ve $z$'yi $0$'a gönderir. Demek ki bütün $u$ ve $v$'ler için $\operatorname{ad} u \operatorname{ad} v = 0$ ve $\kappa = 0$'dır.

| $\mathbb{C}$ üzerindeki cebir | boyut | $\kappa$'nın rankı | çözülebilir | yarı basit |
| --- | --- | --- | --- | --- |
| $\mathfrak{n}_3$ | $3$ | $0$ | evet | hayır |
| $\mathfrak{b}_2$ | $3$ | $1$ | evet | hayır |
| $\mathfrak{sl}_2$ | $3$ | $3$ | hayır | evet |

Formun rankı yarı basit cebir üzerinde en büyüktür. Bu, bölümün sorusuna götürür: $\kappa$, bir cebirin yarı basit olup olmadığını görür mü? Kısım 4.5 bu soruyu karakteristik $0$'da evet diye cevaplar.

::: check chk:kill-opening
1. $\mathfrak{sl}_2$ üzerinde $(\operatorname{ad} e)^2$'nin izinin $0$ olduğunu kontrol edin ve sıfırdan farklı biricik elemanını verin.
2. $\mathfrak{sl}_2$'de $x = e + f$ için ve $x = e - f$ için $\kappa(x, x)$'i bulun.
3. Tabanı $x$, $y$ ve parantezi $[x, y] = y$ olan cebirin boyutu $2$'dir. $\kappa$'nın matrisini bulun.
:::
