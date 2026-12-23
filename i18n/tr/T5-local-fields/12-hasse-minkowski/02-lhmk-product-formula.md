---
title: "Çarpım formülü"
source: content/T5-local-fields/12-hasse-minkowski/02-lhmk-product-formula.md
source_hash: "59679871"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$a, b \in \mathbb{Q}^\times$ için her $v$ yerinde bir $(a, b)_v$ işareti vardır. @fig:lhmk-product içindeki tabloda sekiz çiftin işaretleri vardır. Her satırda $-1$ işaretlerinin sayısı $0$, $2$ ya da $4$'tür.

::: figure fig:lhmk-product {fig=t5-lhmk-product width=0.9}
Sekiz çift için $(a, b)_v$ sembolleri. Dolu bir kutu $-1$ değeridir. Bu çiftler için başka hiçbir yerde $-1$ değeri yoktur. Her satırdaki dolu kutuların sayısı çift sayıdır.
:::

::: theorem thm:lhmk-product-formula (Çarpım formülü) {lean="none: the proof needs the formulas for the Hilbert symbol together with quadratic reciprocity, which this library has not stated yet"}
$a, b \in \mathbb{Q}^\times$ olsun. O zaman sonlu sayıda yer dışında bütün $v$ yerleri için $(a, b)_v = 1$'dir ve
$$ \prod_v (a, b)_v = 1 . $$ {#eq:lhmk-product-formula}
Çarpım bütün asallar ve $v = \infty$ üzerindendir.
:::

Buna **Hilbert sembolü için çarpım formülü** (product formula for the Hilbert symbol) denir. Hilbert onu karşılıklılık yasasının en iyi biçimi olarak buldu. @prop:padl-product önermesindeki $\prod_v \lvert x \rvert_v = 1$ formülü de aynı biçimdedir. İkisi de $\mathbb{Q}$'nun yerlerinin bağımsız olmadığını söyler.

::: proof
*Sonluluk.* $p$ tek sayıysa ve $a$ ile $b$'nin paylarını ve paydalarını bölmüyorsa iki sayı da $\mathbb{Z}_p$'nin birimidir ve @eq:lqfm-odd, $(a, b)_p = 1$ verir.

*İndirgeme.* Her yerde sembol $a$'ya ve $b$'ye göre çarpımsaldır (@thm:lqfm-symbol; $\mathbb{R}$ üzerinde bu, işaretlerden açıktır). Demek ki @eq:lhmk-product-formula eşitliğinin iki tarafı da çarpımsaldır ve $a$ ile $b$'yi $\mathbb{Q}^\times$'in $-1, 2, 3, 5, 7, \dots$ üreteçleri kümesinden almak yeterlidir. @eq:lqfm-rules gereğince $(p, p)_v = (p, -1)_v$'dir. Demek ki $a = b = -1$ olmadıkça $a \neq b$ alabiliriz. Aşağıdaki durumlarda, değerin $-1$ olabileceği yerleri listeliyoruz. $e(u) = \frac{u - 1}2$ ve $o(u) = \frac{u^2 - 1}8$ ile @thm:lqfm-formulas teoremini kullanıyoruz. $p$ ve $\ell$, tek sayı olan farklı asallar olsun.

1. $e(-1)$ tek sayı olduğundan $(-1, -1)_v$, $v = \infty$ için ve $v = 2$ için $-1$'dir. Öteki bütün yerlerde $1$'dir.
2. Her yerde $(-1, 2)_v = 1$'dir, çünkü $z^2 = -x^2 + 2y^2$'nin $(1, 1, 1)$ sıfırı vardır.
3. $(-1, p)_p = \left(\frac{-1}p\right)$ ve $(-1, p)_2 = (-1)^{e(p)} = (-1)^{(p - 1)/2}$'dir. @thm:qres-supplements teoreminin birinci tamamlayıcı yasası gereğince iki işaret eşittir. Öteki bütün işaretler $1$'dir.
4. $(2, p)_p = \left(\frac2p\right)$ ve $(2, p)_2 = (-1)^{o(p)} = (-1)^{(p^2 - 1)/8}$'dir. İkinci tamamlayıcı yasa gereğince eşittirler.
5. $(p, \ell)_p = \left(\frac\ell p\right)$, $(p, \ell)_\ell = \left(\frac p\ell\right)$ ve $(p, \ell)_2 = (-1)^{e(p)e(\ell)}$'dir. @thm:rcp-reciprocity gereğince çarpım $1$'dir.

Her durumda bütün yerler üzerinden çarpım $1$'dir.
:::

İspatı tersine doğru okuyabiliriz. @eq:lhmk-product-formula eşitliğini başka bir kaynaktan biliyorsak 3. durum ve 4. durum iki tamamlayıcı yasa, 5. durum ise karşılıklılık yasasıdır. Demek ki çarpım formülü Gauss'un üç yasasını içerir ve $4$ ya da $8$ modülünde hiçbir durum ayrımı gerektirmez. @fig:lhmk-reciprocity bunu iki asal çifti için gösterir. Sınıf cismi teorisinin bir ispatında bu yoldan gidilir: T6 çarpım formülünü her sayı cismi için ispatlar ve karşılıklılık yasaları ondan çıkar.

::: figure fig:lhmk-reciprocity {fig=t5-lhmk-reciprocity width=0.95}
İki asalın, $p$ ve $\ell$'nin, sembolleri. $p$ ve $\ell$ yerleri iki Legendre sembolünü, $2$ yeri ise iki asalın da $4$ modülünde $3$ olup olmadığını gösterir. Solda $3$ ve $7$, sağda $5$ ve $7$. Çift sayıda kutu doludur.
:::

::: example ex:lhmk-product (İki çarpım)
1. $(6, 35)$ çifti. $2$'de: $6 = 2 \cdot 3$ ve $35 \equiv 3 \pmod 8$'dir. Demek ki $e(3)e(35) + o(35) = 1 + 1$ çift sayıdır ve işaret $1$'dir. $3$'te işaret $\left(\frac{35}3\right) = \left(\frac23\right) = -1$'dir. $5$'te $\left(\frac65\right) = 1$ ve $7$'de $\left(\frac67\right) = \left(\frac{-1}7\right) = -1$'dir. Çarpım $1$'dir.
2. $(-1, -21)$ çifti. $\infty$, $2$, $3$ ve $7$'deki dört işaret $-1$'dir. Demek ki $x^2 + z^2 = -21y^2$'nin dört yerde hiçbir sıfırı yoktur.
:::

::: corollary cor:lhmk-one-place (Bir yer serbesttir) {lean="none: the proof needs the product formula for the Hilbert symbol, which this library has not stated yet"}
$Q$, $\mathbb{Q}$ üzerinde rankı $3$ olan bir form olsun. $Q$'nun $\mathbb{Q}_v$'de hiçbir sıfırının olmadığı $v$ yerlerinin sayısı sonludur ve çift sayıdır. $Q$'nun, belki biri dışında bütün $v$ yerleri için $\mathbb{Q}_v$'de bir sıfırı varsa bu yerde de bir sıfırı vardır.
:::

::: proof
@thm:form-orthogonal-basis gereğince $Q = \langle a, b, c \rangle$ alabiliriz. @eq:lqfm-ternary gereğince $Q$'nun ancak ve ancak $(-ac, -bc)_v = -1$ ise $\mathbb{Q}_v$'de hiçbir sıfırı yoktur. Teorem gereğince bu yerlerin sayısı sonludur ve çift sayıdır. En çok $1$ olan bir çift sayı $0$'dır.
:::

Demek ki @sec:lhmk-opening kısmında $2$ yeri serbestti. Bunun yerine başka bir yerden de tasarruf edebilirdik. $\langle 5, 7, -13 \rangle$ için en kolay yol, $\infty$, $2$, $5$ ve $7$'yi kontrol etmek ve $13$ hakkında hiçbir şey söylememektir.

::: pitfall pit:lhmk-real-place (Gerçek yeri unutmayın)
Yalnızca asallar üzerinden çarpım her zaman $1$ değildir. $(-1, -1)$ için işareti $-1$ olan yalnızca bir asal, $2$, vardır. Bir koniğin kötü asallarını sayar ve bir tek sayı bulursanız ya bir yanlış vardır ya da koniğin hiçbir gerçek noktası yoktur. İkinci bir tuzak $2$ asalıdır. İşareti bir Legendre sembolü değildir ve $(3, 7)_2$'de olduğu gibi, $a$ ve $b$ tek sayı olsa bile $-1$ olabilir.
:::

::: check chk:lhmk-product-formula
1. $(10, 21)$'in bütün işaretlerini hesaplayın ve çarpım formülünü kontrol edin.
2. $\left(\frac{5}{103}\right)$'ü $(5, 103)$ çiftiyle bulun.
3. Bir koniğin $\mathbb{R}$'de ve bütün $p \neq 2, 3$ için $\mathbb{Q}_p$'de bir noktası vardır. $2$ ve $3$ yerleri hakkında ne söyleyebilirsiniz?
:::
