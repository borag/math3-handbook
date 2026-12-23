---
title: "Alt köşe ne söyler"
source: content/A10-homological-algebra/08-spectral-sequences/05-spsq-five-term.md
source_hash: "09b71348"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birçok problemde diferansiyeller bilinmez, ama konumların çoğu $0$'dır. O zaman sayfanın biçimi tam diziler verir. Bu kısımda bunlardan üç tane vardır. İkisi, $r$. sayfadan itibaren iki ucundaki başka hiçbir diferansiyel sıfırdan farklı olamıyorsa, bir $d_r$ diferansiyelinin
$$ 0 \to E_\infty^{p,q} \to E_r^{p,q} \xrightarrow{\ d_r\ } E_r^{p+r,\,q-r+1} \to E_\infty^{p+r,\,q-r+1} \to 0 $$ {#eq:spsq-one-differential}
tam dizilerinden gelir. Bunlar $H$'nin katmanlarının dizileriyle birleştirilir.

## Beş terim

::: theorem thm:spsq-five-term (Beş terimli tam dizi) {lean="none: the statement uses the convergence of a spectral sequence to a filtered limit, which Mathlib does not have"}
$E_2^{p,q} \Rightarrow H^{p+q}$ birinci bölgede olsun. Şu dizi tamdır:
$$ 0 \to E_2^{1,0} \to H^1 \to E_2^{0,1} \xrightarrow{\ d_2\ } E_2^{2,0} \to H^2 $$ {#eq:spsq-five-term}
$d_2$ dışındaki morfizmalar kenar morfizmalarıdır.
:::

::: proof
@prop:spsq-first-quadrant gereğince $E_\infty^{1,0} = E_2^{1,0}$'dır ve $(0, 1)$ ile $(2, 0)$ konumları $3$. sayfadan sonra değişmez. $(0, 1)$'den çıkan ya da $(2, 0)$'a varan ve sıfırdan farklı olabilen biricik diferansiyel $d_2\colon E_2^{0,1} \to E_2^{2,0}$'dır. $(0, 1)$'e soldan hiçbiri varmaz ve $(2, 0)$'dan hiçbiri çıkmaz. Demek ki onun için @eq:spsq-one-differential tamdır. @eq:spsq-first-quadrant-filtration gereğince şu tam dizi vardır:
$$ 0 \to E_\infty^{1,0} \to H^1 \to E_\infty^{0,1} \to 0 , $$
ve $E_\infty^{2,0} \cong F^2H^2$, $H^2$'nin bir alt nesnesidir. Demek ki $H^1 \to E_2^{0,1}$'in çekirdeği $E_2^{1,0}$, görüntüsü $\ker d_2$'dir. $E_2^{2,0} \to H^2$'nin çekirdeği $\operatorname{im} d_2$'dir.
:::

Buna **beş terimli tam dizi** (five-term exact sequence) denir. @fig:spsq-five-term köşeyi gösterir. $H^2$'nin iki katmanı daha olduğundan dizi $H^2$'de durur. @exr:spsq-seven-term iki terim daha bulur.

::: figure fig:spsq-five-term {fig=a10-spsq-five-term width=0.95}
$2$. sayfanın alt köşesi. Toplam derece $1$'in iki konumu vardır ve dizinin konumlarına değen biricik diferansiyel $d_2$'dir.
:::

## İki satır

::: proposition prop:spsq-two-rows (İki satır) {lean="none: the statement uses the convergence of a spectral sequence to a filtered limit, which Mathlib does not have"}
$E_2^{p,q} \Rightarrow H^{p+q}$ birinci bölgede olsun ve $s \geq 1$, $q \notin \{0, s\}$ için $E_2^{p,q} = 0$ olacak biçimde olsun. O zaman şu uzun tam dizi vardır:
$$ \cdots \to E_2^{n,0} \to H^n \to E_2^{n-s,s} \xrightarrow{\ d_{s+1}\ } E_2^{n+1,0} \to H^{n+1} \to \cdots . $$ {#eq:spsq-two-rows}
:::

::: proof
Sıfırdan farklı bir $d_r$'nin $s$ satırından $0$ satırına gitmesi gerekir, dolayısıyla $s - r + 1 = 0$ ve $r = s + 1$'dir. Demek ki $E_{s+1} = E_2$ ve $E_{s+2} = E_\infty$'dur ve @eq:spsq-one-differential, $d_{s+1}\colon E_2^{n-s,s} \to E_2^{n+1,0}$ için geçerlidir. $H^n$'nin köşegeninde iki konum, $(n - s, s)$ ve $(n, 0)$, vardır. Demek ki
$$ 0 \to E_\infty^{n,0} \to H^n \to E_\infty^{n-s,s} \to 0 $$
tamdır. Bu dizileri bütün $n$'ler için birleştirin. $H^n \to E_2^{n-s,s}$'nin görüntüsü $E_\infty^{n-s,s} = \ker d_{s+1}$'dir. $E_2^{n+1,0} \to H^{n+1}$'in çekirdeği $E_2^{n+1,0} \to E_\infty^{n+1,0}$'ınkidir, o da $\operatorname{im} d_{s+1}$'dir. $H^n \to E_2^{n-s,s}$'nin çekirdeği, $E_2^{n,0}$'ın görüntüsü olan $E_\infty^{n,0}$'dır.
:::

@fig:spsq-two-rows, $s = 2$ durumunu gösterir.

::: figure fig:spsq-two-rows {fig=a10-spsq-two-rows width=0.95}
Satırları $0$ ve $2$ olan bir sayfa. Yalnızca $d_3$ sıfırdan farklı olabilir. Renkli yol uzun tam dizinin bir parçasıdır: $E_2^{3,0}$'dan $H^3$'e, $E_2^{1,2}$'ye ve $d_3$ ile $E_2^{4,0}$'a.
:::

::: example ex:spsq-two-rows (Cevaptan sayfaya)
$K$ üzerindeki vektör uzaylarından bir birinci bölge spektral dizisinin eşit iki satırı vardır, $E_2^{p,0} \cong E_2^{p,2} \cong V^p$, ve öteki bütün satırlar $0$'dır. Limiti $H^0 = K$ ve $n > 0$ için $H^n = 0$'dır. $V^p$'ler nedir?

$s = 2$ ile @eq:spsq-two-rows gereğince $E_2^{n,0} = V^n$ grubu, $E_2^{n-3,2} = V^{n-3}$ ile $H^n$'nin arasında durur. $n = 0$ için dizi $V^0 \cong H^0 = K$ verir. $n = 1$ ve $n = 2$ için $V^{n-3}$ grubu $0$'dır, dolayısıyla $V^n$, $H^n = 0$'ın bir alt uzayıdır. $n \geq 3$ için $H^{n-1}$ ve $H^n$ terimleri $0$'dır, dolayısıyla $d_3\colon V^{n-3} \to V^n$ bir izomorfizmadır. Demek ki
$$ V^p \cong K \ \text{ şunlar için: } \ p = 0, 3, 6, \dots , \qquad V^p = 0 \ \text{ öteki her değer için: } p . $$
Böyle bir spektral dizi vardır. @prop:spsq-adapted önermesinin ispatının son parçası gereğince, $x \mapsto y$ çiftlerinin ve tek bir elemanın bir direkt toplamı onu verir.
:::

Demek ki bilinen bir limit, burada bütün pozitif derecelerde $0$, diferansiyelleri zorunlu kılar.

## İki sütun ve bir sayım

::: proposition prop:spsq-two-columns (İki sütun) {lean="none: the statement uses the convergence of a spectral sequence to a filtered limit, which Mathlib does not have"}
$E_2^{p,q} \Rightarrow H^{p+q}$, $p \notin \{0, 1\}$ için $E_2^{p,q} = 0$ olan bir spektral dizi olsun. Her $n$ için şu tam dizi vardır:
$$ 0 \to E_2^{1,n-1} \to H^n \to E_2^{0,n} \to 0 . $$ {#eq:spsq-two-columns}
:::

@exr:spsq-two-columns ispatı ister. Bölüm 5'teki evrensel katsayı teoremi ve Künneth teoremi bu biçimdedir ve Bölüm 9 onları bu yolla bulur.

Yalnızca sonlu sayıda konum sıfırdan farklıysa ve bunlar sonlu boyutlu vektör uzaylarıysa, her $r$ sayfası için
$$ \sum_{p,q} (-1)^{p+q} \dim E_r^{p,q} = \sum_n (-1)^n \dim H^n $$ {#eq:spsq-euler}
olur (@exr:spsq-euler). Demek ki hiçbir diferansiyel bilinmese de sayfa, limitin *Euler karakteristiği*ni belirler. @sec:spsq-opening kısmının kompleksi için @eq:spsq-euler her sayfada $0$ verir.

::: check chk:spsq-five-term
1. @eq:spsq-five-term içinde $H^1 = H^2 = 0$ olsun. $E_2$ için ne sonuç çıkar?
2. $s = 1$ ve $n = 0, 1$ için @eq:spsq-two-rows dizisini yazın. Onu beş terimli diziyle karşılaştırın.
3. Birinci bölgedeki $2$. sayfada $\dim E_2^{0,0} = \dim E_2^{2,1} = 1$ ve $\dim E_2^{0,2} = 2$'dir ve öteki bütün konumlar $0$'dır. Olanaklı bütün durumlarda bütün $H^n$'lerin boyutlarını bulun.
:::
