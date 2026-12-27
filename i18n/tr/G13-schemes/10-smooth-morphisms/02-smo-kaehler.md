---
title: "Bir cebirin diferansiyelleri"
source: content/G13-schemes/10-smooth-morphisms/02-smo-kaehler.md
source_hash: "79445ee9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Türetmeler ve evrensel olanı

$A \to B$ halkaların bir homomorfizması ve $M$ bir $B$-modülü olsun. Bir *$A$-türetmesi*, bütün $b, b' \in B$ için $D(bb') = b\,D(b') + b'D(b)$ olan ve $A$'nın elemanlarının $a$ görüntüleri için $D(a) = 0$ olan toplamsal bir $D : B \to M$ dönüşümüdür. Çarpım kuralı $D$'nin $A$-doğrusal olduğunu gösterir. $A$-türetmeleri bir $\operatorname{Der}_A(B, M)$ $B$-modülü oluşturur. Bütün ötekilerin kendisinden geldiği tek bir türetme istiyoruz.

::: definition def:smo-kaehler (Diferansiyeller)
$A \to B$ halkaların bir homomorfizması olsun. $\Omega_{B/A}$ **Kähler diferansiyelleri modülü** (module of Kähler differentials), her $b \in B$ için bir $db$ üreteci ve şu bağıntıları olan $B$-modülüdür:
$$ d(b + b') = db + db', \qquad d(bb') = b\,db' + b'\,db, \qquad da = 0 $$ {#eq:smo-relations}
Bağıntılar $b, b' \in B$ için ve $A$'nın elemanlarının bütün $a$ görüntüleri için yazılır. $d : B \to \Omega_{B/A}$ dönüşümü bir $A$-türetmesidir.
:::

::: lean def:smo-kaehler
:::

$\Omega_{B/A}$ üzerinde bir doğrusal dönüşüm, $db$'ler için bağıntıları sağlayan bir değerler seçimidir. Demek ki her $B$-modülü $M$ için bir birebir eşlememiz vardır:
$$ \operatorname{Hom}_B(\Omega_{B/A}, M) \to \operatorname{Der}_A(B, M), \qquad h \mapsto h \circ d . $$ {#eq:smo-universal}
Her türetme yalnız bir biçimde $d$ üzerinden geçer (@fig:smo-kaehler). G7'de fonksiyon cismi $K$ olan bir eğri için başka bir tanım vardır: bir diferansiyel, $K$'nin türetmeleri üzerinde bir doğrusal formdur (G7, @def:cdiv-differential). $M = K$ ile @eq:smo-universal gereğince türetmeler $\Omega_{K/k}$'nin dual uzayıdır. Bu uzayın boyutu sonludur, dolayısıyla kendi ikinci dualidir. Bu yüzden iki kavram uyuşur ve $df$ aynıdır.

::: figure fig:smo-kaehler {fig=g13-smo-kaehler width=0.75}
$B$'den bir $M$ modülüne giden bir $D$ türetmesi $d$ evrensel türetmesi üzerinden geçer. $h$ doğrusal dönüşümü $db$'yi $D(b)$'ye gönderir ve bunu yapan yalnızca odur.
:::

::: proposition prop:smo-jacobian (Denklemlerden diferansiyeller) {lean="none: this library has not stated the Jacobian criterion for the quotient by the relations yet"}
$P = A[x_i : i \in I]$ herhangi bir değişkenler kümesinde bir polinom halkası ve $B = P/(f_j : j \in J)$ olsun. O zaman $\Omega_{P/A}$ serbesttir ve tabanı $(dx_i)_{i \in I}$'dir. $\Omega_{B/A}$ $B$-modülünü, şu bağıntılarla, $dx_i$'ler üretir:
$$ \sum_i \frac{\partial f_j}{\partial x_i}\,dx_i = 0 \qquad (j \in J) . $$ {#eq:smo-jacobian}
Demek ki sonlu sayıda değişken ve denklem için $\Omega_{B/A}$, her denklem için bir sütunu olan $(\partial f_j/\partial x_i)$ *Jacobi matrisinin* koçekirdeğidir.
:::

::: proof
$N$, üreteçleri $e_i$'ler ve bağıntıları $\sum_i (\partial f_j/\partial x_i)e_i = 0$ olan $B$-modülü olsun. $D : P \to N$, $f \mapsto \sum_i (\partial f/\partial x_i)e_i$, dönüşümü bir $A$-türetmesidir. $D(gf_j) = g\,D(f_j) + f_jD(g) = 0$'ı sağlar, çünkü $B$'de $f_j = 0$'dır ve $N$'nin bağıntıları gereğince $D(f_j) = 0$'dır. Demek ki $D(x_i) = e_i$ olan bir $D : B \to N$ $A$-türetmesi verir. @eq:smo-universal gereğince $h(dx_i) = e_i$ olan bir $h : \Omega_{B/A} \to N$ doğrusal dönüşümü vardır.

Öteki yönde $e_i$'yi $dx_i$'ye göndeririz. Bu, bağıntılara uyar, çünkü @eq:smo-relations kuralları $\Omega_{B/A}$'da $\sum_i (\partial f_j/\partial x_i)dx_i = d(f_j(x)) = 0$'ı verir. İki dönüşüm birbirinin tersidir, çünkü $dx_i$'ler $\Omega_{B/A}$'yı üretir. $J = \varnothing$ için $P$ hakkındaki iddiayı elde ederiz.
:::

Her $A$-cebirinin böyle bir sunumu vardır, dolayısıyla önerme bütün diferansiyeller modüllerini hesaplar.

::: example ex:smo-node-cusp (Düğüm ve sivri nokta)
$k$ bir cisim olsun. $B = k[x, y]/(xy)$ düğümü için $\Omega_{B/k}$ modülünün üreteçleri $dx$, $dy$ ve bağıntısı $y\,dx + x\,dy = 0$'dır. $B = k[x, y]/(y^2 - x^3)$ sivri noktalı eğrisi için bağıntı $2y\,dy = 3x^2dx$'tir. İki durumda da matris orijinde $0$'dır. Demek ki @eq:qcoh-rank-matrix gereğince $\Omega_{B/k}$'nin lifinin boyutu orada $2$'dir.

Düğümün öteki her noktasında $x$ ya da $y$, $0$ değildir ve boyut $1$'dir. Sivri noktalı eğrinin başka bir noktasında $x$ ve $y$'nin ikisi de $0$'dan farklıdır. Her karakteristikte $2$ ya da $3$ tersinirdir, dolayısıyla boyut yine $1$'dir (@fig:smo-cusp).
:::

::: figure fig:smo-cusp {fig=g13-smo-cusp width=0.75}
$y^2 = x^3$ sivri noktalı eğrisinin noktalarında diferansiyellerin lifinin boyutu. Pürüzsüz noktalarda $1$, orijinde $2$'dir. Sağdaki resim onu $(t^2, t^3)$ noktasının $t$ parametresi üzerinde gösterir.
:::

::: example ex:smo-gaussian (Gauss tam sayıları)
$\mathbb{Z}$ üzerinde $\mathbb{Z}[i] = \mathbb{Z}[x]/(x^2 + 1)$ için tek bir $di$ üreteci ve $2i\,di = 0$ bağıntısı vardır. $i$ tersinir olduğundan $\Omega_{\mathbb{Z}[i]/\mathbb{Z}} \cong \mathbb{Z}[i]/(2)$'dir. Dört elemanı vardır ve desteği $2$ üzerindeki $(1 + i)$ noktasıdır. Bu, $x^2 + 1$'in çift katlı bir kökünün olduğu asaldır.
:::

## Köşegenin ideali

Şemalar üzerinde işleyecek olan ikinci bir kuruluş vardır. $B$'nin iki kopyası, $\operatorname{Spec} B \times_{\operatorname{Spec} A}\operatorname{Spec} B$ üzerinde $b \otimes 1$ ve $1 \otimes b$ fonksiyonlarını verir. Bunların farkı, $b$'nin birinci noktadan ikinciye değişimidir. $db$ diferansiyeli, ikinci mertebeden terimler farkıyla, bu değişimdir.

::: proposition prop:smo-diagonal (Köşegenden diferansiyeller)
$I$, $B \otimes_A B \to B$ çarpmasının çekirdeği olsun. O zaman $I/I^2$ bir $B$-modülüdür ve
$$ \Omega_{B/A} \to I/I^2, \qquad db \mapsto 1 \otimes b - b \otimes 1 $$ {#eq:smo-diagonal}
bir izomorfizmadır.
:::

::: proof
$\delta(b) = 1 \otimes b - b \otimes 1 \in I$ koyun. $I/I^2$ modülü $(B \otimes_A B)/I = B$ üzerinde bir modüldür. Demek ki $b \otimes 1$ ve $1 \otimes b$ onun üzerinde aynı biçimde, $b$ olarak, etki eder.
$$ \delta(bb') = (1 \otimes b)\,\delta(b') + (b' \otimes 1)\,\delta(b) $$
formülü $\delta : B \to I/I^2$'nin bir $A$-türetmesi olduğunu gösterir. Bu, @eq:smo-diagonal doğrusal dönüşümünü verir. $\sum b_i \otimes c_i \in I$ ise $\sum b_ic_i = 0$'dır, dolayısıyla bu eleman $\sum (b_i \otimes 1)\,\delta(c_i)$'dir. Bu yüzden dönüşüm örtendir.

Tersi için, $\Omega = \Omega_{B/A}$ ile $B \oplus \Omega$, çarpımı $(b, \omega)(b', \omega') = (bb', b\omega' + b'\omega)$ olan halka olsun. $b \otimes c \mapsto (bc, b\,dc)$ dönüşümü halkaların bir $B \otimes_A B \to B \oplus \Omega$ homomorfizmasıdır. $I$'yı $0 \oplus \Omega$'nın içine, dolayısıyla $I^2$'yi $0$'a gönderir. $\delta(b) \mapsto db$ olan bir $I/I^2 \to \Omega$ doğrusal dönüşümü elde ederiz. Bu, @eq:smo-diagonal dönüşümünün tersidir, çünkü $\delta(b)$'ler $I/I^2$'yi, $db$'ler ise $\Omega$'yı üretir.
:::

::: lean prop:smo-diagonal
:::

Bu ispattaki halka genel olarak yararlıdır. Bir $B \to C$ homomorfizması ve bir $C$-modülü $M$ için $C \oplus M$, $(c, m)(c', m') = (cc', cm' + c'm)$ olan halka olsun. $M = C$ için bu $C[\varepsilon]$'dur. $B$'den $C \oplus M$'ye giden bir $b \mapsto (b, D(b))$ dönüşümü, ancak ve ancak $D$ bir $A$-türetmesi ise $A$-cebirlerinin bir homomorfizmasıdır. Demek ki bir türetme, değerleri bir modülde olan bir teğet vektördür.

::: check chk:smo-kaehler
1. $B = A/I$ için ve $B = A[x]/(x^2 - x)$ için $\Omega_{B/A}$'yı hesaplayın.
2. Düğüm için $\Omega_{B/k}$'de, $x\omega = 0$ ve $y\omega = 0$ olan bir $\omega \neq 0$ elemanı bulun.
3. $k$'nin karakteristiği $p$ olsun. Bir $k$-cebiri $B$'deki bütün $b$'ler için $d(b^p) = 0$ olduğunu gösterin.
4. $k[x] \otimes_k k[x] = k[x, y]$'de $b = x^2$ için $\delta(b)$'yi yazın ve onu $(y - x)^2$ modülünde indirgeyin.
:::
