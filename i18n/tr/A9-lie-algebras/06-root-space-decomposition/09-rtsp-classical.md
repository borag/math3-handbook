---
title: "Klasik cebirlerin kökleri"
source: content/A9-lie-algebras/06-root-space-decomposition/09-rtsp-classical.md
source_hash: "ae2ebd16"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{sl}_n$ için $H$ olarak köşegen matrisler iş gördü. Çarpık simetrik matrislerin cebirinde ise köşegen olan biricik matris $0$'dır. Önce $\mathfrak{so}_m$'nin modelini, $H$ köşegen olacak biçimde değiştiririz.

## $\mathfrak{so}_m$ ve $\mathfrak{sp}_{2n}$ için ortak bir model

Bir $S$ kare matrisi için $x^TS + Sx = 0$ olan $x$ matrisleri bir Lie cebiri oluşturur (@def:lalg-classical). Bu cebir $S = I$ için $\mathfrak{so}_m$, $S = J_n$ için $\mathfrak{sp}_{2n}$'dir. $1 \leq i \leq n$ için $i' = n + i$ ve $o = 2n + 1$ yazar, şu $B$ formlarını kullanırız. Bölüm 1'de formun harfi $\beta$ idi; burada $\beta$ bir köktür.

- $\mathfrak{so}_{2n}$ için, $B(e_i, e_{i'}) = B(e_{i'}, e_i) = 1$ olan ve öteki bütün değerleri $0$ olan simetrik form; demek ki $S = \begin{bmatrix} 0 & I \\ I & 0 \end{bmatrix}$'dir;
- $\mathfrak{so}_{2n+1}$ için aynı değerler, bir $e_o$ taban vektörü daha ve $B(e_o, e_o) = 1$;
- $\mathfrak{sp}_{2n}$ için, $B(e_i, e_{i'}) = 1 = -B(e_{i'}, e_i)$ olan alterne form; demek ki Bölüm 1'deki gibi $S = J_n$'dir.

Bunun çarpık simetrik matrislerle ilişkisi nedir? $\mathbf{v}^T\mathbf{w}$ standart formu ve $u_1, \dots, u_{2n}$ standart tabanı olan $\mathbb{C}^{2n}$'de
$$ e_k = \tfrac{1}{\sqrt2}(u_k + iu_{n+k}), \qquad e_{k'} = \tfrac{1}{\sqrt2}(u_k - iu_{n+k}) $$ {#eq:rtsp-change-basis}
vektörleri için $e_k^Te_k = \tfrac12(1 - 1) = 0$ ve $e_k^Te_{k'} = \tfrac12(1 + 1) = 1$'dir. $P$, sütunları bunlar olan, $m$ tek sayı olduğunda bir $u_o$ sütunu daha olan matris olsun. O zaman $P^TP = S$'dir ve Bölüm 1'e göre $x \mapsto P^{-1}xP$ dönüşümü, çarpık simetrik matrislerden $S$'nin cebiri üzerine bir izomorfizmadır. Bunun için $i \in \mathbb{C}$ gerekir. $\mathbb{R}$ üzerinde iki cebir $m \geq 3$ için izomorf değildir. $E_{n+k,k} - E_{k,n+k}$ çarpık simetrik matrisi $u_k$'yi $u_{n+k}$'ye, $u_{n+k}$'yi de $-u_k$'ye götürür. Demek ki $e_k$, $-i$ özdeğeriyle, $e_{k'}$ ise $i$ özdeğeriyle bu matrisin bir özvektörüdür. Yeni modelde bu matris, köşegen bir matris olan $-i(E_{kk} - E_{k'k'})$'dir.

Üç durumun hepsinde $H$, şu matrislerin kümesi olsun:
$$ h = \sum_{i=1}^n h_i(E_{ii} - E_{i'i'}), \qquad \varepsilon_i(h) = h_i . $$ {#eq:rtsp-classical-h}
Demek ki $e_i$'nin ağırlığı $\varepsilon_i$, $e_{i'}$'nün ağırlığı $-\varepsilon_i$ ve $e_o$'nun ağırlığı $0$'dır. $\dim H = n$'dir.

## Dört liste

::: proposition prop:rtsp-classical-roots (Klasik cebirlerin kökleri) {lean="none: a computation of the roots of the classical algebras; Mathlib does not have them"}
$L$, tablodaki cebirlerin $\mathbb{C}$ üzerinde biri olsun; $H$, $\mathfrak{sl}_{n+1}$ için izi $0$ olan köşegen matrisler, ötekiler için @eq:rtsp-classical-h eşitliğindeki gibi olsun. O zaman $H$, boyutu $n$ olan maksimal bir toral alt cebirdir ve kökler tablodakilerdir.

| $L$ | Koşul | Kökler, $i \neq j$ olmak üzere | Sayı |
| --- | --- | --- | --- |
| $\mathfrak{sl}_{n+1}$ | $n \geq 1$ | $\varepsilon_i - \varepsilon_j$ | $n(n + 1)$ |
| $\mathfrak{so}_{2n+1}$ | $n \geq 1$ | $\pm\varepsilon_i \pm \varepsilon_j$ ve $\pm\varepsilon_i$ | $2n^2$ |
| $\mathfrak{sp}_{2n}$ | $n \geq 1$ | $\pm\varepsilon_i \pm \varepsilon_j$ ve $\pm2\varepsilon_i$ | $2n^2$ |
| $\mathfrak{so}_{2n}$ | $n \geq 2$ | $\pm\varepsilon_i \pm \varepsilon_j$ | $2n(n - 1)$ |

$\pm\varepsilon_i \pm \varepsilon_j$'de işaretlerin dört seçimi de bulunur.
:::

::: proof
$\mathfrak{sl}_{n+1}$ cebiri @ex:rtsp-sln-roots örneğidir. $L$ öteki üç cebirden biri olsun. @ex:kill-semisimple örneğine göre yarı basittir.

*$H$ maksimal toraldır.* Her $h \in H$ köşegendir ve $L$'nin içindedir, çünkü $B(he_i, e_{i'}) + B(e_i, he_{i'}) = h_i - h_i = 0$ ve $he_o = 0$'dır. Demek ki $\operatorname{ad} h$, $\mathfrak{gl}_m$ üzerinde köşegenleştirilebilirdir, değişmez $L$ alt uzayı üzerinde de öyledir (@lem:inv-restriction-diagonalizable). Demek ki $H$ toraldır. $x \in L$, $H$ ile değişmeli olsun. O zaman $x$, $\mathbb{C}^m$'nin her ağırlık uzayını kendi içine götürür. $\pm\varepsilon_1, \dots, \pm\varepsilon_n$ ağırlıkları ile $m$ tek sayı olduğunda $0$ birbirinden farklıdır, dolayısıyla bu uzaylar taban vektörlerinin gerdiği doğrulardır. Demek ki $x$ köşegendir ve elemanları $d_i$, $d_{i'}$, $d_o$'dur. $B(xe_i, e_{i'}) + B(e_i, xe_{i'}) = 0$ koşulu $d_{i'} = -d_i$ verir, $2B(xe_o, e_o) = 0$ ise $d_o = 0$ verir. Demek ki $x \in H$'dir.

*Kök vektörleri.* Aşağıdaki matrisler $L$'nin içindedir ve her $\operatorname{ad} h$'nin özvektörleridir. İndisler $i \neq j$ koşulunu sağlar ve $\varepsilon_i + \varepsilon_j$ bulunan satırlarda $i < j$ alırız.

| Kök | $\mathfrak{so}_m$'deki vektör | $\mathfrak{sp}_{2n}$'deki vektör |
| --- | --- | --- |
| $\varepsilon_i - \varepsilon_j$ | $E_{ij} - E_{j'i'}$ | $E_{ij} - E_{j'i'}$ |
| $\varepsilon_i + \varepsilon_j$ | $E_{ij'} - E_{ji'}$ | $E_{ij'} + E_{ji'}$ |
| $-\varepsilon_i - \varepsilon_j$ | $E_{j'i} - E_{i'j}$ | $E_{j'i} + E_{i'j}$ |
| $\varepsilon_i$, $-\varepsilon_i$ | $m = 2n + 1$ için $E_{io} - E_{oi'}$, $E_{i'o} - E_{oi}$ | yok |
| $2\varepsilon_i$, $-2\varepsilon_i$ | yok | $E_{ii'}$, $E_{i'i}$ |

İkinci satırı kontrol ederiz. $x = E_{ij'} \mp E_{ji'}$ matrisi $e_{j'}$'yü $e_i$'ye, $e_{i'}$'yü $\mp e_j$'ye, öteki taban vektörlerini de $0$'a götürür. Koşul veren biricik çift $e_{j'}, e_{i'}$'dür:
$$ B(xe_{j'}, e_{i'}) + B(e_{j'}, xe_{i'}) = B(e_i, e_{i'}) \mp B(e_{j'}, e_j) = 1 \mp B(e_{j'}, e_j) . $$
Simetrik durumda $B(e_{j'}, e_j) = 1$'dir ve üstteki işaret $0$ verir. Alterne durumda $B(e_{j'}, e_j) = -1$'dir ve alttaki işaret $0$ verir. $(i, j')$ ve $(j, i')$ yerlerinin ikisinin de ağırlığı $\varepsilon_i + \varepsilon_j$'dir, dolayısıyla $x$ bir özvektördür. Öteki satırlar aynı biçimde kontrol edilir.

*Başka kök yoktur.* Tablodaki fonksiyonlar birbirinden farklıdır ve $0$ değildir, dolayısıyla bu vektörler ile $H$'nin bir tabanı doğrusal bağımsızdır. Çiftleri sayarız. İlk üç satır $n(n - 1) + 2 \cdot \tfrac12n(n - 1) = 2n(n - 1)$ vektör verir, son satırlar ise kendi durumlarında $2n$ vektör daha verir. Demek ki $H$ ile birlikte, $\mathfrak{so}_{2n}$'de $2n(n - 1) + n = n(2n - 1)$, $\mathfrak{so}_{2n+1}$ ve $\mathfrak{sp}_{2n}$'de $2n(n - 1) + 2n + n = n(2n + 1)$ bağımsız eleman vardır. Bunlar cebirlerin boyutlarıdır (@prop:lalg-classical-dimensions). Demek ki vektörler $L$'nin bir tabanını oluşturur ve her kök listededir.
:::

## Eş kökler ve uzunluklar

Eş kökler @alg:rtsp-root-spaces algoritmasından çıkar. $\mathfrak{so}_{2n+1}$'deki $\varepsilon_i$ için hesap, @ex:rtsp-root-so3 örneğinin hesabıdır. $H$'nin $a_i = E_{ii} - E_{i'i'}$ elemanları cinsinden eş kökler şunlardır:
$$ h_{\varepsilon_i - \varepsilon_j} = a_i - a_j, \qquad h_{\varepsilon_i + \varepsilon_j} = a_i + a_j, \qquad h_{\varepsilon_i} = 2a_i, \qquad h_{2\varepsilon_i} = a_i . $$ {#eq:rtsp-classical-coroots}
@prop:kill-classical gereğince Killing formu $\mathfrak{so}_m$ üzerinde $(m - 2)\operatorname{tr}(xy)$, $\mathfrak{sp}_{2n}$ üzerinde $(2n + 2)\operatorname{tr}(xy)$'dir ve $\operatorname{tr}(a_ia_j) = 2\delta_{ij}$'dir. Demek ki $t_{\varepsilon_i}$, $\tfrac{1}{2(m-2)}a_i$ ya da $\tfrac{1}{4(n+1)}a_i$'dir ve
$$ (\varepsilon_i, \varepsilon_j) = \frac{\delta_{ij}}{2(m - 2)} \ \text{ cebir: } \mathfrak{so}_m, \qquad (\varepsilon_i, \varepsilon_j) = \frac{\delta_{ij}}{4(n + 1)} \ \text{ cebir: } \mathfrak{sp}_{2n} . $$ {#eq:rtsp-classical-form}
Demek ki $\varepsilon_1, \dots, \varepsilon_n$, $E$'nin, vektörlerinin uzunlukları eşit olan ortogonal bir tabanıdır. Kökleri, ortak bir çarpan farkıyla, $\varepsilon_i$'ler standart taban olmak üzere $\mathbb{R}^n$'de çizebiliriz.

::: example ex:rtsp-so5 ($\mathfrak{so}_5$'in kökleri)
Burada $n = 2$ ve $m = 5$'tir. Sekiz kök $\pm\varepsilon_1$, $\pm\varepsilon_2$ ve $\pm\varepsilon_1 \pm \varepsilon_2$'dir (@fig:rtsp-so5) ve $2 + 8 = 10 = \dim\mathfrak{so}_5$'tir. @eq:rtsp-classical-form eşitliğinden, $\pm\varepsilon_i$ kısa kökleri için $(\alpha, \alpha) = \tfrac16$, uzun kökler için $\tfrac13$'tür. Uzunlukların oranı $\sqrt2$'dir. $\alpha = \varepsilon_2$ ve $\beta = \varepsilon_1 - \varepsilon_2$ alın. $\beta$'nın $\alpha$ boyunca dizisi $\varepsilon_1 - \varepsilon_2$, $\varepsilon_1$, $\varepsilon_1 + \varepsilon_2$'dir, dolayısıyla $r = 0$, $q = 2$ ve $\langle\beta, \alpha\rangle = -2$'dir. Bu, $\beta(2a_2) = -2$ ile uyuşur. Öteki yönde $\langle\alpha, \beta\rangle = \varepsilon_2(a_1 - a_2) = -1$'dir. $\alpha + \beta = \varepsilon_1$ toplamının eş kökü $2a_1$'dir, ama $h_\alpha + h_\beta = a_1 + a_2$'dir. Demek ki eş kökler kökler gibi toplanmaz.
:::

::: figure fig:rtsp-so5 {fig=a9-rtsp-so5 width=0.6}
$\mathfrak{so}_5$'in sekiz kökü: eksenler üzerinde dört $\pm\varepsilon_i$ kısa kökü ve köşegenler üzerinde dört $\pm\varepsilon_1 \pm \varepsilon_2$ uzun kökü. Her kökün altında, $1' = 3$, $2' = 4$ ve $o = 5$ olmak üzere, kök vektörü yazılıdır.
:::

::: example ex:rtsp-sp4 ($\mathfrak{sp}_4$'ün kökleri)
Sekiz kök $\pm2\varepsilon_1$, $\pm2\varepsilon_2$ ve $\pm\varepsilon_1 \pm \varepsilon_2$'dir (@fig:rtsp-sp4). Şimdi eksenlerin üzerindeki kökler, $(\alpha, \alpha) = \tfrac{4}{12} = \tfrac13$ ile uzun, köşegenlerin üzerindekiler ise $\tfrac{2}{12} = \tfrac16$ ile kısadır. Resim, $\mathfrak{so}_5$'in resminin $45$ derece döndürülmüşüdür, dolayısıyla eksenler ile köşegenler yer değiştirir. Bölüm 9, iki cebirin izomorf olduğunu gösterir.
:::

::: figure fig:rtsp-sp4 {fig=a9-rtsp-sp4 width=0.6}
$\mathfrak{sp}_4$'ün sekiz kökü: eksenler üzerinde dört $\pm2\varepsilon_i$ uzun kökü ve köşegenler üzerinde dört $\pm\varepsilon_1 \pm \varepsilon_2$ kısa kökü. Her kökün altında, $1' = 3$ ve $2' = 4$ olmak üzere, kök vektörü yazılıdır.
:::

::: example ex:rtsp-so4 ($\mathfrak{so}_4$'ün kökleri)
Dört kök olan $\pm(\varepsilon_1 - \varepsilon_2)$ ve $\pm(\varepsilon_1 + \varepsilon_2)$, birbirine ortogonal iki doğru üzerindedir (@fig:rtsp-so4). Farklı doğrulardan alınan köklerin ne toplamı ne de farkı bir köktür, dolayısıyla $\mathfrak{sl}_2$'nin iki kopyası arasındaki parantezler $0$'dır. İkisinin birlikte boyutu $6 = \dim\mathfrak{so}_4$'tür. Demek ki $\mathfrak{so}_4 = S_{\varepsilon_1 - \varepsilon_2} \oplus S_{\varepsilon_1 + \varepsilon_2}$, $\mathfrak{sl}_2$'ye izomorf iki idealin direkt toplamıdır. Bu, @prop:lalg-so4 önermesindeki izomorfizmanın resimden okunmuş hâlidir.
:::

::: figure fig:rtsp-so4 {fig=a9-rtsp-so4 width=0.45}
$\mathfrak{so}_4$'ün birbirine ortogonal iki doğru üzerindeki dört kökü. Her doğru, $\mathfrak{sl}_2$'ye izomorf bir ideale aittir.
:::

## Küçük durumlar

- $\mathfrak{so}_2$'nin boyutu $1$'dir, dolayısıyla değişmelidir ve yarı basit değildir. $h_1(E_{11} - E_{22})$ matrisleri cebirin tamamıdır ve hiç kök yoktur. Tablonun son satırda $n \geq 2$ istemesinin nedeni budur.
- $\mathfrak{so}_3$'ün kökleri $\pm\varepsilon_1$, $\mathfrak{sp}_2 = \mathfrak{sl}_2$'nin kökleri $\pm2\varepsilon_1$'dir. Her iki durumda da $L = S_\alpha \cong \mathfrak{sl}_2$'dir.

::: check chk:rtsp-classical
1. $\mathfrak{so}_6$'nın ve $\mathfrak{sl}_4$'ün kaçar kökü vardır? $H$'nin boyutlarını da karşılaştırın.
2. $\mathfrak{sp}_4$'te $\varepsilon_1 - \varepsilon_2$'nin $2\varepsilon_2$ boyunca dizisini bulun ve eş kökle karşılaştırarak kontrol edin.
3. $\mathfrak{so}_4$'ün $\varepsilon_1 + \varepsilon_2$ ve $\varepsilon_1 - \varepsilon_2$ için kök vektörlerini yazın ve bunların birbiriyle değişmeli olduğunu kontrol edin.
:::
