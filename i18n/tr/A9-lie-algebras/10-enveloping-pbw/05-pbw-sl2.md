---
title: "U(sl2)'de hesap yapmak"
source: content/A9-lie-algebras/10-enveloping-pbw/05-pbw-sl2.md
source_hash: "2fb35f30"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yeniden yazma

$\mathfrak{sl}_2$'nin tabanını $f < h < e$ ile sıralarız. $U(\mathfrak{sl}_2)$'nin PBW tabanı $f^ah^be^c$ tek terimlilerinden oluşur. Bir kelimeyi bu tabanda yazmak için, yanlış sıradaki komşu çiftlerini şu kurallarla birer birer kaldırırız:
$$ hf = fh - 2f, \qquad ef = fe + h, \qquad eh = he - 2e . $$ {#eq:pbw-sl2-rules}

::: example ex:pbw-reorder (İki kelime)
$ef^2$ kelimesi üç yer değiştirme gerektirir:
$$ ef^2 = (fe + h)f = f(ef) + hf = f(fe + h) + fh - 2f = f^2e + 2fh - 2f . $$ {#eq:pbw-eff}
Bu, $[e, f^k] = kf^{k-1}(h - k + 1)$'in $k = 2$ durumudur. @fig:pbw-reordering içindeki resim adımları bir ağaç olarak gösterir. $e^2f$ kelimesi için
$$ e^2f = e(fe + h) = (fe + h)e + he - 2e = fe^2 + 2he - 2e . $$ {#eq:pbw-eef}
:::

::: figure fig:pbw-reordering {fig=a9-pbw-reordering width=0.9}
$ef^2$ kelimesi @eq:pbw-sl2-rules kurallarıyla yeniden yazılır. Altı çizili olan yanlış bir çifti bulunan her kelimenin iki çocuğu vardır: yerleri değiştirilmiş kelime ve çiftin yerinde parantezin bulunduğu kelime. Gölgeli yapraklar sıralıdır ve toplamları $f^2e + 2fh - 2f$'dir.
:::

::: algorithm alg:pbw-rewrite (Bir PBW tabanında yeniden yazma)
Girdi: sıralı bir $x_1, \dots, x_d$ tabanı ve yapı sabitleriyle verilen bir Lie cebiri ve kelimelerin bir $u$ bileşimi. Çıktı: $u$'nun PBW tabanındaki katsayıları.

1. $u$'nun bir $w$ kelimesini, $a$ katsayısıyla birlikte $u$'dan çıkarın. Hiç kelime kalmadıysa durun.
2. $w$ sıralı ise sonuçta $w$'nin katsayısına $a$ ekleyin ve 1. adıma gidin.
3. Değilse $i > j$ olmak üzere $w = vx_ix_jv'$'dür. $u$'ya $a \cdot vx_jx_iv'$ ve $a \cdot v[x_i, x_j]v'$ ekleyin ve 1. adıma gidin.
:::

Algoritma durur: 3. adımda yeni kelimelerden birinin uzunluğu aynıdır ve bir inversiyonu eksiktir, ötekiler daha kısadır. Her adım bir kelimenin yerine, $U(L)$'de ona eşit olan bir eleman koyar. @thm:pbw-theorem gereğince sonuç, $w$'nin ve yanlış çiftin seçimlerine bağlı değildir.

```go file=examples/A9/pbw/pbw.go region=rewrite
for len(u) > 0 {
    for w, a := range u {
        delete(u, w)
        i := descent(w) // the first i with w[i] > w[i+1], or -1
        if i < 0 {
            out.add(w, a)
            continue
        }
        x, y := w[i], w[i+1]
        u.add(w[:i]+string([]byte{y, x})+w[i+2:], a) // the swap
        for l, b := range c[x][y] {                  // the bracket
            if b.Sign() != 0 {
                v := w[:i] + string([]byte{byte(l)}) + w[i+2:]
                u.add(v, new(big.Rat).Mul(a, b))
            }
        }
    }
}
return out
```

## Ağırlıklar

$\operatorname{ad} h$, $u \mapsto hu - uh$ dönüşümü $U(\mathfrak{sl}_2)$'nin tamamında tanımlıdır. $[h, uv] = [h, u]v + u[h, v]$ çarpım kuralını sağlar. $[h, f] = -2f$, $[h, h] = 0$ ve $[h, e] = 2e$'den şunu elde ederiz:
$$ [h, f^ah^be^c] = 2(c - a)\, f^ah^be^c . $$ {#eq:pbw-weight}
Demek ki PBW tabanı $\operatorname{ad} h$'nin özvektörlerinden oluşur. $2(c - a)$'ya tek terimlinin ağırlığı deriz (@fig:pbw-weights). $\mathbb{C}$ üzerinde $U(\mathfrak{sl}_2)$'nin bir elemanı, ancak ve ancak $a = c$ olan tek terimlilerin bir bileşimi ise $h$ ile değişmelidir.

::: figure fig:pbw-weights {fig=a9-pbw-weights width=0.9}
Derecesi en çok $3$ olan $20$ tek terimli, $\operatorname{ad} h$ altındaki ağırlıklarına göre. Ağırlığı $0$ olan sütun gölgelidir. Merkezî elemanlar bu türden tek terimlilerin bileşimleridir.
:::

## Merkez

Bu parçada $k = \mathbb{C}$'dir. Şu elemanı alalım:
$$ c = ef + fe + \tfrac12 h^2 = 2fe + h + \tfrac12 h^2 \in U(\mathfrak{sl}_2) . $$ {#eq:pbw-c}

::: proposition prop:pbw-center-sl2 ($U(\mathfrak{sl}_2)$'nin merkezi) {lean="none: needs the PBW theorem and the Casimir element, which Mathlib does not have"}
$\mathbb{C}$ üzerinde $U(\mathfrak{sl}_2)$'nin merkezi $\mathbb{C}[c]$'dir ve $1, c, c^2, \dots$ kuvvetleri doğrusal bağımsızdır.
:::

$c$ harfi $f^ah^be^c$'de üs olarak anlamını korur; $c$ elemanı hiçbir zaman bir üste gelmez. Bölüm 2'nin üç olgusunu kullanırız. $V(m)$ modülünün bir $v_0, \dots, v_m$ tabanı vardır ve $e$, $h$, $f$ bunun üzerinde $\lambda = m$ ile @eq:sltw-action formülleriyle etki eder. Her $\lambda \in \mathbb{C}$ için aynı formüller, tabanı $v_0, v_1, v_2, \dots$ olan uzay üzerinde bir modül tanımlar (@prop:sltw-infinite). Ona burada $M(\lambda)$ deriz. Ayrıca $c$, $V(m)$ üzerinde $\tfrac12m(m + 2)$ skaleriyle etki eder (@prop:sltw-c-scalar).

::: proof
*$c$'nin kuvvetleri merkezîdir.* Soldan çarpmayla $V = U(\mathfrak{sl}_2)$ modülü ve @prop:sltw-c-central, $x \in \mathfrak{sl}_2$ ve $u \in U(\mathfrak{sl}_2)$ için $c(xu) = x(cu)$ verir. $u = 1$ için bu $cx = xc$'dir. Demek ki $c$ üreteçlerle değişmelidir ve merkezîdir. Demek ki $\mathbb{C}[c]$ merkezin içindedir.

*Merkezî bir eleman bir polinom verir.* $z$ merkezî olsun. $h$ ile değişmelidir, dolayısıyla @eq:pbw-weight gereğince, yalnızca sonlu sayıda $g_a$ polinomu $0$'dan farklı olmak üzere
$$ z = \sum_{a \ge 0} f^a g_a(h) e^a $$ {#eq:pbw-weight-zero}
biçimindedir. $M(\lambda)$'da $ev_0 = 0$ ve $hv_0 = \lambda v_0$'dır, dolayısıyla $zv_0 = g_0(\lambda)v_0$'dır. $z$, $f$ ile değişmeli ve $v_i = f^iv_0/i!$ olduğundan $z$, $M(\lambda)$'nın tamamında $g_0(\lambda)$ skaleriyle etki eder. Aynısı $\lambda = m$ ile $V(m)$ üzerinde de geçerlidir.

*$g_0$'ın simetrisi.* $m \ge 0$ bir tam sayı olsun. $M(m)$'de $w = v_{m+1}$ vektörü $ew = (m - (m + 1) + 1)v_m = 0$ ve $hw = (m - 2(m + 1))w = (-m - 2)w$'yi sağlar. Demek ki $zw = g_0(-m - 2)w$'dir. Ama $z$, $M(m)$ üzerinde $g_0(m)$ ile etki eder ve $w \neq 0$'dır. Demek ki $g_0(m) = g_0(-m - 2)$'dir. $q(t) = g_0(t - 1)$ koyalım. O zaman $t = 1, 2, 3, \dots$ için $q(t) = q(-t)$'dir. Sonsuz sayıda sıfırı olan bir polinom $0$'dır, dolayısıyla her $t$ için $q(t) = q(-t)$'dir ve $q$, $t^2$'nin bir polinomudur. Demek ki $g_0(\lambda)$, $(\lambda + 1)^2 = 2 \cdot \tfrac12\lambda(\lambda + 2) + 1$'in bir polinomudur. Demek ki bir $P$ polinomu için $g_0(\lambda) = P(\tfrac12\lambda(\lambda + 2))$'dir.

*Fark $0$'dır.* $y = z - P(c)$ olsun. Merkezîdir ve her $V(m)$ üzerinde $g_0(m) - P(\tfrac12m(m + 2)) = 0$ ile etki eder. $y \neq 0$ olduğunu varsayalım ve yeni $g_a$ polinomlarıyla $y = \sum_a f^ag_a(h)e^a$ yazalım. $a$, $g_a \neq 0$ olan en küçük indis olsun. $m \ge a$ için $y$'yi $v_a \in V(m)$'ye uygulayın. $a' > a$ olan $e^{a'}$'lü terimler $0$ verir. @eq:sltw-action gereğince $e^av_a = m(m - 1) \cdots (m - a + 1)v_0$'dır ve bu $0$ değildir. Ayrıca $f^av_0 = a!\,v_a$'dır. Demek ki $0 = yv_a$, $g_a(m)v_a$'nın sıfırdan farklı bir katıdır ve bütün $m \ge a$ tam sayıları için $g_a(m) = 0$'dır. O zaman $g_a = 0$'dır, bir çelişki. Demek ki $z = P(c)$'dir.

*Bağımsızlık.* Bir $P$ polinomu için $P(c) = 0$ ise her $m \ge 0$ için $P(\tfrac12m(m + 2)) = 0$'dır. Demek ki $P = 0$'dır.
:::

@exr:pbw-center-sl2 alıştırması merkezi baş terimlerle yeniden bulur.

## Sonlu boyutlu modüller

Sonsuz boyutlu bir cebirin, $0$ dışında sonlu boyutlu hiçbir modülü olmayabilir. Karakteristik $0$'da $A_1(k)$ Weyl cebiri bir örnektir (@prop:lmod-weyl-no-finite). Onun $\partial x - x\partial = 1$ bağıntısı @eq:pbw-sl2-rules kurallarına benzer ve @ex:pbw-weyl-graded gereğince onun dereceli cebiri de bir polinom halkasıdır. Ama bir komütatörün izi $0$'dır ve $1$'in izi boyuttur. $U(\mathfrak{sl}_2)$'de hiçbir komütatör sıfırdan farklı bir skaler değildir: @ex:pbw-counit örneğindeki $\varepsilon$ homomorfizması her komütatörü $0$'a gönderir. $\mathbb{C}$ üzerinde her $m + 1 \ge 1$ boyutunda tek bir indirgenemez $V(m)$ modülü vardır (@thm:sltw-classification). Dereceli cebir bu farkı görmez (@fig:pbw-weyl-compare).

::: figure fig:pbw-weyl-compare {fig=a9-pbw-weyl-compare width=0.9}
Karakteristik $0$'da, dereceli cebiri bir polinom halkası olan iki cebir. $\mathbb{C}$ üzerinde $U(\mathfrak{sl}_2)$'nin her $1, 2, 3, \dots$ boyutunda tek bir indirgenemez modülü vardır. Weyl cebirinin sıfırdan farklı sonlu boyutlu modülü yoktur.
:::

::: check chk:pbw-sl2
1. $h^2f$ ve $eh^2$'yi $f < h < e$ için PBW tabanında yazın.
2. $c^2 - 4c$, $V(2)$ üzerinde hangi skalerle etki eder? $U(\mathfrak{sl}_2)$'de $c^2 - 4c = 0$ mıdır?
3. $U(\mathfrak{sl}_2)$'nin, $h$ ile değişmeli olan ve merkezî olmayan bir elemanını bulun.
:::
