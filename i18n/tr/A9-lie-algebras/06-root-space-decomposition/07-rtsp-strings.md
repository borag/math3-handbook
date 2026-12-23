---
title: "Kök dizileri"
source: content/A9-lie-algebras/06-root-space-decomposition/07-rtsp-strings.md
source_hash: "eb9edc76"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Son ispat, tek bir $\alpha$ kökünün katlarını kullandı. Şimdi ikinci bir $\beta$ kökü alır ve ondan başlayarak $\alpha$ adımlarıyla yürürüz.

## Bir kökten geçen dizi

::: definition def:rtsp-string (Kök dizileri)
$\alpha, \beta \in \Phi$ ve $\beta \neq \pm\alpha$ olsun. $i \in \mathbb{Z}$ olmak üzere $\beta + i\alpha$ biçimindeki köklerin kümesine $\beta$'nın $\alpha$ boyunca **kök dizisi** (root string) denir.
:::

::: lean def:rtsp-string
:::

$\beta$, $\alpha$'nın bir katı olmadığından, @thm:rtsp-dim-one gereğince hiçbir $\beta + i\alpha$, $0$ değildir.

::: proposition prop:rtsp-string (Dizilerde boşluk yoktur)
$\alpha, \beta \in \Phi$ ve $\beta \neq \pm\alpha$ olsun.

1. Öyle $r, q \geq 0$ tam sayıları vardır ki $\beta + i\alpha$ ancak ve ancak $-r \leq i \leq q$ ise bir köktür.
2. $\beta(h_\alpha) = r - q$'dur. Özellikle $\beta(h_\alpha)$ bir tam sayıdır.
3. $\alpha + \beta$ bir kök olduğunda $[L_\alpha, L_\beta] = L_{\alpha + \beta}$'dır.
:::

::: proof
$K$, $i \in \mathbb{Z}$ olan $L_{\beta + i\alpha}$ uzaylarının toplamı olsun. @prop:rtsp-additive gereğince $K$, $\operatorname{ad}$ altında $S_\alpha$'nın bir modülüdür. $L_{\beta + i\alpha}$ üzerinde $h_\alpha$ elemanı $(\beta + i\alpha)(h_\alpha) = \beta(h_\alpha) + 2i$ ile etki eder. $\beta + i\alpha$ fonksiyonlarının hiçbiri $0$ değildir. Demek ki sıfırdan farklı her toplam terimi bir kök uzayıdır ve boyutu $1$'dir (@thm:rtsp-dim-one). Demek ki $h_\alpha$'nın $K$ üzerindeki özdeğerlerinin katlılığı $1$'dir. Bunlar paritesi aynı olan tam sayılardır. Demek ki $0$ ve $1$ sayılarından en çok biri özdeğerdir. @cor:sltw-count gereğince $0$ ile $1$'in katlılıklarının toplamı, $K$'nin indirgenemez toplam terimlerinin sayısıdır, dolayısıyla bu sayı en çok $1$'dir. $K \neq 0$ olduğundan $K$ indirgenemezdir ve bir $m \geq 0$ için $K \cong V(m)$'dir.

1. $h_\alpha$'nın $V(m)$ üzerindeki özdeğerleri $m, m - 2, \dots, -m$ sayılarının hepsidir. Demek ki $\beta + i\alpha$'nın bir kök olduğu $i$'ler, boşluksuz bir $-r \leq i \leq q$ aralığı oluşturur. Bu aralık $i = 0$'ı içerir, dolayısıyla $r, q \geq 0$'dır.

2. En büyük özdeğer $\beta(h_\alpha) + 2q = m$, en küçüğü $\beta(h_\alpha) - 2r = -m$'dir. İki eşitliğin toplamı $2\beta(h_\alpha) + 2q - 2r = 0$'dır.

3. $h$'nin $V(m)$ üzerinde $m$'den farklı bir özdeğerini alın. @eq:sltw-action eşitliğinden $e$ elemanı bunun özuzayını bir sonraki daha büyük özdeğerin özuzayı üzerine götürür, çünkü oradaki çarpan $0$ değildir. $\alpha + \beta$ bir kök ise $L_\beta$'nın özdeğeri en büyük özdeğer değildir. Demek ki $\operatorname{ad} e_\alpha$, $L_\beta$'yı $L_{\alpha + \beta}$ üzerine götürür.
:::

::: lean prop:rtsp-string
:::

Dizideki köklerin sayısı $r + q + 1 = m + 1$'dir. $\alpha = \varepsilon_1 - \varepsilon_2$ ve $\beta = \varepsilon_2 - \varepsilon_3$ olan $\mathfrak{sl}_3$ için dizi $\beta, \alpha + \beta$'dır. Demek ki $r = 0$, $q = 1$ ve $\beta(h_\alpha) = -1$'dir; bu, $h_2 - h_3$'ün $\operatorname{diag}(1, -1, 0)$'daki değeridir.

@fig:rtsp-string içindeki resim daha uzun bir dizi gösterir. Bu dizi, $G_2$ denilen, boyutu $14$ olan bir Lie cebirinde bulunur. Kök resminde, $\alpha_2$'nin $\alpha_1$ boyunca dizisinde dört kök olacak biçimde iki $\alpha_1$ ve $\alpha_2$ kökü vardır.

::: figure fig:rtsp-string {fig=a9-rtsp-string width=0.85}
$G_2$'de $\alpha_2$'nin $\alpha_1$ boyunca dizisi, $V(3)$ modülü olarak. Her kökün altında $h_{\alpha_1}$'deki değeri yazılıdır. Üstteki oklar $\operatorname{ad} e_{\alpha_1}$, alttaki oklar $\operatorname{ad} f_{\alpha_1}$'dir.
:::

::: corollary cor:rtsp-reflection-closed (Tam sayılar ve yansıtılmış kökler)
$\alpha, \beta \in \Phi$ olsun. O zaman $\beta(h_\alpha) \in \mathbb{Z}$ ve $\beta - \beta(h_\alpha)\alpha \in \Phi$'dir.
:::

::: proof
$\beta = \pm\alpha$ için sayı $\pm2$'dir ve $\beta - \beta(h_\alpha)\alpha = -\beta$ bir köktür. $\beta \neq \pm\alpha$ için sayı $r - q$'dur ve $-r \leq q - r \leq q$ olduğundan $\beta - (r - q)\alpha$ dizidedir.
:::

::: lean cor:rtsp-reflection-closed
:::

Dizide $\beta + i\alpha$ kökü $\beta + (q - r - i)\alpha$'ya gider. Demek ki $\gamma \mapsto \gamma - \gamma(h_\alpha)\alpha$ dönüşümü her diziyi ters çevirir. $V(m)$'de bu, $k$ ve $-k$ özdeğerleri arasındaki simetridir.

## $G_2$'de bir kökün dizileri

$G_2$'nin kökleri $\pm\alpha_1$, $\pm\alpha_2$, $\pm(\alpha_1 + \alpha_2)$, $\pm(2\alpha_1 + \alpha_2)$, $\pm(3\alpha_1 + \alpha_2)$, $\pm(3\alpha_1 + 2\alpha_2)$ olmak üzere $12$ fonksiyondur. Cebiri Bölüm 9 kurar. Burada listeyi bir hesabın verisi olarak kullanırız ve dizileri bu kısmın programı hesaplar. $\alpha_1$ boyunca diziler, @fig:rtsp-g2-strings içindeki resmin satırlarıdır. Uzunlukları $1, 4, 4, 1$'dir ve $\pm\alpha_1$ köklerinin ikisiyle birlikte $10 + 2 = 12$ eder.

::: figure fig:rtsp-g2-strings {fig=a9-rtsp-g2-strings width=0.7}
$G_2$'nin $12$ kökü, $\alpha_1$'e paralel satırlar hâlinde. Dört satır, $1, 4, 4, 1$ kökü olan, $\alpha_1$ boyunca dizilerdir. Ortadaki satır $-\alpha_1, 0, \alpha_1$'i tutar. $0$ bir kök olmadığından bu satır bir kök dizisi değildir.
:::

Ortadaki satır, tanımdaki $\beta \neq \pm\alpha$ koşulunun nedenidir. Modülü $H \oplus L_\alpha \oplus L_{-\alpha}$'dır; burada $0$ ağırlığının katlılığı $\dim H$'dir. Önceki kısmın konusu bu modüldü.

::: algorithm alg:rtsp-strings (Kök dizileri)
Girdi: sonlu bir $\Phi$ kök kümesi ve $\beta \neq \pm\alpha$ olan $\alpha, \beta \in \Phi$. Çıktı: $r$ ve $q$.

1. $r = 0$ koyun. $\beta - (r + 1)\alpha \in \Phi$ olduğu sürece $r$'yi $1$ artırın.
2. $q = 0$ koyun. $\beta + (q + 1)\alpha \in \Phi$ olduğu sürece $q$'yu $1$ artırın.
3. $r$ ve $q$'yu döndürün.
:::

$\Phi$ sonlu olduğundan döngüler durur ve dizide boşluk olmadığından dizinin tamamını bulur. Çıktı, hiçbir matris olmadan $\beta(h_\alpha) = r - q$'yu verir. Programda `phi` köklerin kümesidir ve `plus(alpha, s)`, $s\alpha$'yı ekler.

```go file=examples/A9/roots/roots.go region=string
for phi[beta.plus(alpha, -(r+1)).key()] {
    r++
}
for phi[beta.plus(alpha, q+1).key()] {
    q++
}
return r, q
```

::: example ex:rtsp-string-matrix (Dizilerden tam sayılar)
$\mathfrak{sl}_4$'te $\alpha = \varepsilon_2 - \varepsilon_3$ olsun. $\beta = \varepsilon_1 - \varepsilon_2$ için $\beta + \alpha = \varepsilon_1 - \varepsilon_3$ fonksiyonu bir köktür, $\beta + 2\alpha$ ve $\beta - \alpha$ değildir. Demek ki $r = 0$, $q = 1$ ve $\beta(h_\alpha) = -1$'dir. $\beta = \varepsilon_1 - \varepsilon_4$ için ne $\beta + \alpha$ ne de $\beta - \alpha$ bir köktür, dolayısıyla $\beta(h_\alpha) = 0$'dır. İkisi de $h_\alpha = \operatorname{diag}(0, 1, -1, 0)$ ile uyuşur.
:::

::: check chk:rtsp-strings
1. Bir dizinin sayıları $r = 2$ ve $q = 1$'dir. Bu dizi hangi $V(m)$ modülüdür ve köklerinin $h_\alpha$'daki değerleri nelerdir?
2. $\alpha, \beta \in \Phi$, $\beta \neq \pm\alpha$ ve $\beta(h_\alpha) < 0$ olsun. $\alpha + \beta$'nın bir kök olduğunu gösterin.
3. $G_2$'de $\alpha_1$'in $\alpha_2$ boyunca dizisini kök listesinden bulun ve $\alpha_1(h_{\alpha_2})$ tam sayısını bulun.
:::
