---
title: İmzalar ve diyagramlar
source: content/F14-monoidal-categories/03-string-diagrams/02-strd-diagrams.md
source_hash: "865760ff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İkinci bir kişinin aynı resmi çizebilmesi için neyi yazmamız gerekir? İpleri, kutuları ve her kutunun yerini yazmamız gerekir.

Bu bölümde *sözcük*, harflerden oluşan parantezsiz sonlu bir dizidir, yani @def:mlch-word anlamında bir yalın sözcüktür. Boş sözcük $()$ ile gösterilir. $p$ sözcüğünün ardından $q$ sözcüğünün gelmesiyle oluşan sözcük için $p \, q$, bir $S$ kümesinin harfleriyle yazılan bütün sözcüklerin kümesi için $S^*$ yazarız.

::: definition def:strd-signature (Monoidal imza)
Bir $\Sigma$ **monoidal imza**sı (monoidal signature), elemanlarına *harf* denen bir $S$ kümesinden, elemanlarına *kutu* denen bir $B$ kümesinden ve iki $s, t \colon B \to S^*$ dönüşümünden oluşur. $s(f)$ sözcüğü $f$ kutusunun *kaynağı*, $t(f)$ ise *hedefi*dir. $f \colon s(f) \to t(f)$ yazarız.
:::

$f$'nin kaynağı, $f$'ye yukarıdan giren ipleri listeler; hedefi ise ondan aşağıya çıkan ipleri listeler. Her iki sözcük de boş olabilir. Bir $s \colon () \to ()$ kutusu bir skaleri gösterir.

::: example ex:strd-signature (İki imza)
1. Bir monoidin imzasında bir $a$ harfi ve iki kutu vardır: çarpım için $m \colon a \, a \to a$, birim için $i \colon () \to a$.
2. Bu kısmın örnekleri için $a$, $b$, $c$ harflerini ve $f \colon a \, b \to c$, $g \colon c \to b \, a$ ve $k \colon a \to ()$ kutularını alıyoruz.
:::

$a \, a$ sözcüğüne bir $a \to a$ kutusu uygulanırsa bunun hangi $a$'ya uygulandığını söylememiz gerekir. Bu yüzden listemizin her adımı bir kutuyu ve onun yanındaki bütün ipleri belirtir.

::: definition def:strd-diagram (Katman, diyagram)
$\Sigma$ bir monoidal imza olsun. Bir *katman*, bir $f$ kutusundan ve iki $u, v \in S^*$ sözcüğünden oluşan bir $(u, f, v)$ üçlüsüdür. Kaynağı $u \, s(f) \, v$ sözcüğü, hedefi ise $u \, t(f) \, v$ sözcüğüdür. $\Sigma$ üzerinde bir $d \colon p \to q$ **ip diyagramı** (string diagram), birbirine uyan $l_1, \dots, l_n$ katmanlarının sonlu bir dizisidir. $l_1$'in kaynağı $p$'dir, her $l_{i+1}$'in kaynağı $l_i$'nin hedefidir ve $l_n$'nin hedefi $q$'dur. $n = 0$ için bu, $p = q$ demektir ve katmanı olmayan bu diyagram için $1_p$ yazarız.
:::

Bir diyagramın *resminde* her katman yatay bir şerittir ve birinci katman en üsttedir. $(u, f, v)$ katmanının şeridinde $u$'nun ipleri $f$ kutusunun solundan, $v$'nin ipleri ise sağından aşağıya iner. İki şerit arasındaki sınırda, @fig:strd-layers içinde olduğu gibi, bir sözcük okuruz.

::: figure fig:strd-layers {fig=f14-strd-layers width=0.9}
@ex:strd-three örneğindeki diyagram ve üç katmanı. Kesikli çizgiler resmi şeritlere böler ve her çizginin sağındaki sözcük, çizginin kestiği ipleri listeler. Sağdaki sütun katmanları verir.
:::

::: example ex:strd-three (Üç kutu)
@ex:strd-signature örneğindeki $f$, $g$ ve $k$ kutularıyla, katmanları $((), f, c)$, $(c, g, ())$, $(c \, b, k, ())$ olan $a \, b \, c \to c \, b$ diyagramını alıyoruz. Sınırlardaki sözcükler $a \, b \, c$, sonra $c \, c$, sonra $c \, b \, a$, sonra $c \, b$'dir. $f$ kutusu öbür ikisine değmez, bu yüzden daha sonra da uygulanabilir. Bu, iki liste daha verir:
$$ (a \, b, g, ()) , \ \bigl( (), f, b \, a \bigr) , \ (c \, b, k, ()) \qquad \text{ve} \qquad (a \, b, g, ()) , \ (a \, b \, b, k, ()) , \ \bigl( (), f, b \bigr) . $$
$k$ kutusu, $g$'nin oluşturduğu $a$ ipini kullanır, dolayısıyla $k$ her zaman $g$'den sonra gelir. Bu üç liste, bütün sıralardır.
:::

Diyagramlar üzerinde üç işleme ihtiyacımız var.

- *Bileşke.* $d \colon p \to q$ ve $e \colon q \to r$ için $e \circ d \colon p \to r$, $d$'nin katmanları ve onların ardından $e$'nin katmanları olsun.
- *Solda ipler.* Bir $x$ sözcüğü ve $d \colon p \to q$ için $x \cdot d \colon x \, p \to x \, q$ diyagramının, $d$'nin her $(u, f, v)$ katmanı için bir $(x \, u, f, v)$ katmanı olsun.
- *Sağda ipler.* Aynı şekilde $d \cdot y \colon p \, y \to q \, y$ diyagramının katmanları $(u, f, v \, y)$'dir.

$x \cdot (e \circ d) = (x \cdot e) \circ (x \cdot d)$, $(x \, x') \cdot d = x \cdot (x' \cdot d)$ ve $(x \cdot d) \cdot y = x \cdot (d \cdot y)$ kuralları geçerlidir; ilk ikisinin sağ taraf için olanları da geçerlidir. Her iki yan aynı katman listesidir.

::: check chk:strd-diagrams
1. Bir monoidin imzası üzerinde, önce ipin soluna $i$'yi koyan, sonra $m$'yi uygulayan $a \to a$ diyagramını yazın.
2. $(a, m, a)$, $((), m, a)$, $((), m, ())$ diyagramının kaynağı hangi sözcük, hedefi hangi sözcüktür?
3. @ex:strd-three örneğindeki üç listenin hangilerinde $k$, $f$'den daha yukarıdadır?
:::
