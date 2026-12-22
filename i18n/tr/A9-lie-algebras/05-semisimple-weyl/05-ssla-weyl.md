---
title: "Weyl teoremi"
source: content/A9-lie-algebras/05-semisimple-weyl/05-ssla-weyl.md
source_hash: "cf7e0cba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her alt modül için bir tümleyen istiyoruz. Bölüm modülü $1$ boyutlu aşikâr bir modül olduğunda Casimir elemanı bir tümleyen verir. O zaman doğrusal dönüşümlerden oluşan bir modül, genel durumu buna indirger.

## Koboyutu $1$ olan alt modüller

Yarı basit bir cebir $1$ boyutlu her modül üzerinde $0$ olarak etki eder. Çünkü $L = [L, L]$'dir (@cor:kill-ideals) ve $\mathfrak{gl}_1$ değişmeli olduğundan parantezler $0$ olarak etki eder. Demek ki koboyutu $1$ olan bir $W$ alt modülü için $V/W$ bölüm modülü her zaman aşikârdır, yani $LV \subseteq W$'dir.

::: lemma lem:ssla-codim-one (Koboyutu bir olan alt modüller) {lean="none: a step in the proof of Weyl's theorem that uses the Casimir element; Mathlib has neither"}
$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri olsun. $V$ sonlu boyutlu bir $L$-modülü ve $W$, $\dim V/W = 1$ olan bir alt modül olsun. O zaman $V = W \oplus X$ olan, $1$ boyutlu aşikâr bir $X$ alt modülü vardır.
:::

::: proof
Gördüğümüz gibi $LV \subseteq W$'dir. Aynı anda bütün yarı basit cebirler için, $\dim W$ üzerinden tümevarım yaparız. $W = 0$ ise $LV = 0$'dır ve $X = V$ alırız.

*Durum 1: $W$ indirgenemez değildir.* $U$, $W$'nin $0 \neq U \neq W$ olan bir alt modülü olsun. O zaman $W/U$'nun $V/U$'daki koboyutu $1$'dir ve $\dim W/U < \dim W$'dir. Tümevarımla $V/U$'nun, şu eşitliği sağlayan $1$ boyutlu bir $\tilde X/U$ alt modülü vardır:
$$ V/U = W/U \oplus \tilde X/U . $$
Şimdi $U$'nun $\tilde X$'teki koboyutu $1$'dir ve $\dim U < \dim W$'dir. Yine tümevarımla, $1$ boyutlu aşikâr bir $X$ alt modülü için $\tilde X = U \oplus X$'tir. $W/U$ ve $\tilde X/U$'nun toplamı direkttir, dolayısıyla $W \cap \tilde X = U$'dur. Demek ki $W \cap X \subseteq U \cap X = 0$'dır. $\dim W + \dim X = \dim V$ olduğundan $V = W \oplus X$ elde ederiz.

*Durum 2: $W$ indirgenemezdir ve $L$, $W$ üzerinde $0$ olarak etki eder.* $x, y \in L$ için $xyV \subseteq xW = 0$'dır. Demek ki $[x, y]V = 0$'dır ve $L = [L, L]$ olduğundan $LV = 0$'dır. $W$ uzayının $V$'deki her tümleyeni aşikâr bir alt modüldür.

*Durum 3: $W$ indirgenemezdir ve $L$, $W$ üzerinde $0$ olarak etki etmez.* $K$, $V$ üzerindeki etkinin çekirdeği olsun. $K$ bir idealdir ve $K \neq L$'dir, dolayısıyla $L' = L/K$ yarı basittir (@cor:kill-ideals, madde 3). $V$'deki alt modülleri aynıdır, dolayısıyla $V$'nin sadık olduğunu varsayabiliriz. $W$ modülü sadık olmak zorunda değildir, ama bunun önemi yoktur. $c = c_V$ olsun; bu, @prop:ssla-trace-nondegenerate gereğince vardır.

$LV \subseteq W$ olduğundan ve $c$, $x_iy_i$ çarpımlarının bir toplamı olduğundan $cV \subseteq W$ da geçerlidir. $W$ üzerinde $c$ bir $\lambda$ sayısıdır: $L$ ile değişmelidir ve $W$ indirgenemezdir. $V/W$ üzerinde $c$, $0$'dır. Demek ki $c$'nin $V$ üzerindeki izi $\lambda \dim W + 0$'dır. @prop:ssla-casimir-scalar gereğince bu iz $\dim L \neq 0$'dır, dolayısıyla $\lambda \neq 0$'dır.

$X = \ker c$ olsun. Bu bir alt modüldür ve $\lambda \neq 0$ olduğundan $W \cap X = 0$'dır. $c$'nin görüntüsü $W$'nin içindedir ve $cW = W$'yi içerir. Demek ki $\dim X = \dim V - \dim W = 1$ ve $V = W \oplus X$'tir. $X$ modülünün boyutu $1$'dir, dolayısıyla aşikârdır.
:::

Casimir elemanını yalnızca durum 3 kullanır. Eleman, $W$ üzerinde $\lambda \neq 0$ sayısı, bölüm modülü üzerinde $0$'dır, dolayısıyla çekirdeği aradığımız doğrudur (@fig:ssla-codim-one).

::: figure fig:ssla-codim-one {fig=a9-ssla-codim-one width=0.75}
Düzlem olarak çizilmiş, koboyutu $1$ olan indirgenemez bir $W$ alt modülüyle birlikte bir $V$ modülü. $c$ operatörü $W$'yi $\lambda \neq 0$ ile çarpar ve $V$'nin her $v$ vektörünü $W$'nin içine gönderir. $X$ çekirdeği, $W$'nin dışındaki değişmez doğrudur.
:::

## Genel durum

$V$ ve $W$ $L$-modülleri için $L$, doğrusal dönüşümlerin $\operatorname{Hom}(V, W)$ uzayı üzerinde şöyle etki eder:
$$ (x\varphi)(v) = x\varphi(v) - \varphi(xv) . $$ {#eq:ssla-hom-action}
Operatörler olarak $x\varphi = x_W\varphi - \varphi x_V$'dir. Bu bir modüldür, çünkü
$$ x(y\varphi) = x_Wy_W\varphi - x_W\varphi y_V - y_W\varphi x_V + \varphi y_Vx_V . $$
$x$ ve $y$'nin yerlerini değiştirdiğimizde ortadaki iki terimin toplamı değişmez. Demek ki $x(y\varphi) - y(x\varphi) = [x, y]_W\varphi - \varphi[x, y]_V = [x, y]\varphi$'dir.

@eq:ssla-hom-action gereğince, ancak ve ancak $\varphi$ bir $L$-modülü homomorfizması ise bütün $x \in L$ için $x\varphi = 0$'dır. İspat böyle bir $\varphi$'yi, @fig:ssla-hom-trick içindeki resmin solundaki uzayda, lemmayla bulur.

::: theorem thm:ssla-weyl (Weyl teoremi) {lean="none: Mathlib has no Weyl theorem on complete reducibility in v4.36.0"}
$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri ve $V$ sonlu boyutlu bir $L$-modülü olsun. O zaman $V$'nin her $W$ alt modülünün bir tümleyeni vardır. Demek ki $V$, indirgenemez alt modüllerin bir direkt toplamıdır.
:::

Bu teoreme **tam indirgenebilirlik üzerine Weyl teoremi** (Weyl's theorem on complete reducibility) denir.

::: proof
$W = 0$ ise tümleyen $V$'dir. $W \neq 0$ olsun. $\operatorname{Hom}(V, W)$'de şu alt uzayları alırız:
$$ \mathcal{V} = \{\varphi \mid \varphi|_W = a \operatorname{id}_W \text{, şu sayılardan biri için: } a \in \mathbb{C}\}, \qquad \mathcal{W} = \{\varphi \mid \varphi|_W = 0\} . $$ {#eq:ssla-hom-spaces}
$\varphi|_W = a \operatorname{id}_W$ olmak üzere $\varphi \in \mathcal{V}$ olsun. $x \in L$ ve $w \in W$ için $(x\varphi)(w) = x(aw) - a(xw) = 0$'dır. Demek ki $x\varphi \in \mathcal{W}$'dir. Bu, $\mathcal{V}$ ve $\mathcal{W}$'nin alt modüller olduğunu ve $L\mathcal{V} \subseteq \mathcal{W}$ olduğunu gösterir. $\mathcal{V}$'den $\mathbb{C}$'ye $\varphi \mapsto a$ dönüşümünün çekirdeği $\mathcal{W}$'dir. $\operatorname{id}_W$ bir $V \to W$ doğrusal dönüşümüne genişlediğinden bu dönüşüm örtendir. Demek ki $\dim \mathcal{V}/\mathcal{W} = 1$'dir.

@lem:ssla-codim-one gereğince, bütün $x \in L$ için $x\psi = 0$ olmak üzere $\mathcal{V} = \mathcal{W} \oplus \mathbb{C}\psi$'dir. $\psi \notin \mathcal{W}$ olduğundan $\psi$'yi, $\psi|_W = \operatorname{id}_W$ olacak biçimde bir sayıyla çarpabiliriz. O zaman $\psi : V \to W$ bir $L$-modülü homomorfizmasıdır ve $W$ üzerine bir izdüşümdür. Demek ki $\ker \psi$ bir alt modüldür ve $V = W \oplus \ker \psi$'dir.

İkinci iddia $\dim V$ üzerinden tümevarımla çıkar. $V$, $0$ ya da indirgenemez ise yapılacak bir şey yoktur. $0$ modülü boş toplamdır. $V$'nin $0 \neq W \neq V$ olan bir $W$ alt modülü varsa $V = W \oplus U$'dur ve tümevarımla $W$ ve $U$ indirgenemez alt modüllerin direkt toplamlarıdır.
:::

::: figure fig:ssla-hom-trick {fig=a9-ssla-hom-trick width=0.9}
Solda, $W$ üzerinde bir $a$ sayısı olan $\varphi : V \to W$ dönüşümlerinin $\mathcal{V}$ modülü. $a = 0$ olan dönüşümler $\mathcal{W}$'yi oluşturur. Lemma $\mathbb{C}\psi$ değişmez doğrusunu verir; bu doğru $a = 1$ düzeyini $\psi$ noktasında keser. Sağda, bu $\psi$, $V$'nin $W$ üzerine bir izdüşümüdür ve çekirdeği tümleyendir.
:::

İspat, Kısım 5.2'nin sonuçlarını kullanmadı.

Teorem, A6'nın bir halka üzerindeki modüller hakkındaki ifadesidir. $R \subseteq \operatorname{End}(V)$, $x_V$ operatörlerinin çarpımlarının bütün toplamlarının, $\operatorname{id}$ ile birlikte oluşturduğu cebir olsun. $V$'nin $R$-alt modülleri $L$-alt modülleridir. Demek ki $V$, A6'daki anlamıyla $R$ üzerinde bir [[semisimple-module|yarı basit modüldür]] (@def:ssm-semisimple-module, @thm:ssm-equivalent) ve A6'nın böyle modüller hakkındaki sonuçları $V$ için geçerlidir.

::: example ex:ssla-weyl-v1-v1 ($V(1) \otimes V(1)$ için ispat)
@ex:ssla-v1-v1 örneğindeki gibi $w = v_0 \otimes v_1 - v_1 \otimes v_0$ olmak üzere $V = V(1) \otimes V(1)$'de $W = \mathbb{C}w$ alın. Değişmez izdüşüm
$$ \psi(a \otimes b) = \tfrac12\det(a, b)w, $$
dönüşümüdür; burada $\det(a, b)$, sütunları $a, b$ olan matrisin determinantıdır. $\psi(w) = \tfrac12(1 + 1)w$ olduğundan $W$ üzerinde birim dönüşümdür. $x \in \mathfrak{sl}_2$ için $\det(xa, b) + \det(a, xb) = \operatorname{tr}(x)\det(a, b) = 0$ olduğundan değişmezdir. Çekirdeği simetrik tensörlerin uzayıdır, bu da $U \cong V(2)$'dir.

Casimir elemanı aynı iki alt modülü bulur. $W$ üzerinde $0$, $U$ üzerinde $4$'tür, dolayısıyla $U$ onun $4$ için özuzayıdır.
:::

## Bir tümleyen bulma

Değişmez bir izdüşüm, doğrusal denklemlerin bir çözümüdür. Demek ki bir bilgisayarla bir tümleyen bulabilir ya da tümleyen olmadığını öğrenebiliriz.

::: algorithm alg:ssla-complement (Bir alt modülün bir tümleyeni)
Girdi: bir Lie cebirinin $\mathbb{Q}^n$ üzerindeki $X_1, \dots, X_d$ matrisleri ve bağımsız sütunları bir alt modülü geren bir $n \times r$ matris $M$. Çıktı: bir tümleyenin bir tabanı ya da tümleyen olmadığı cevabı.

1. Her $i$ için $X_iM = MA_i$ olan $r \times r$ matris $A_i$'yi bulun. Bu, alt modül üzerindeki etkinin matrisidir.
2. Bir $r \times n$ matris $P$'nin $rn$ elemanı için $PM = I$ ve $PX_i = A_iP$ doğrusal denklemlerini yazın.
3. Denklemlerin çözümü yoksa tümleyen olmadığı cevabını verin. Değilse $\ker P$'nin bir tabanını döndürün.
:::

O zaman $MP$ matrisi alt modülün üzerine değişmez bir izdüşümdür. Tersine, bir tümleyen böyle bir izdüşüm verir, dolayısıyla adım 3 doğru cevabı verir. Algoritma, $L$'nin yarı basit olmasını gerektirmez. Testlerimizde $V(1) \otimes V(1)$'de $V(2)$ tümleyenini bulur ve $\mathbb{C}e_1 \subseteq \mathbb{C}^2$'nin $\mathfrak{b}_2$ altında tümleyeni olmadığı cevabını verir. Büyük modüller için önce Casimir elemanının özuzayları üzerinde çalışmak daha ucuzdur, çünkü bunların her biri bir alt modüldür.

Bir $X_i$ matrisi için $PX_i = A_iP$ denklemlerini bu döngü yazar; burada `equation`, sisteme sıfırlardan oluşan yeni bir satır ekler.

```go file=examples/A9/casimir/casimir.go region=complement
for a := range r {
    for j := range n { // entry (a, j) of p x - act p = 0
        row := equation()
        for b := range n {
            row[a*n+b].Add(row[a*n+b], x[b][j])
        }
        for b := range r {
            row[b*n+j].Sub(row[b*n+j], act[a][b])
        }
        rhs = append(rhs, new(big.Rat))
    }
}
```

::: check chk:ssla-weyl
1. Lemmanın 3. durumunda ispat, $L$'nin yarı basit olmasını nerede kullanır?
2. $V$, $V(1)$'e izomorf bir alt modülü olan, $4$ boyutlu bir $\mathfrak{sl}_2$-modülü olsun. $V$ hangi modüller olabilir?
3. $\mathbb{C}$ üzerinde yarı basit bir $L$ için $W \subseteq V$ bir alt modül olsun. $V/W$, $V$'ye bir alt modül olarak gömülür mü?
:::
