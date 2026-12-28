---
title: Durumlar ve ölçümler
source: content/D14-computational-complexity/08-quantum/02-bqpc-qubits.md
source_hash: "4affafe8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$m$ bitlik bir makine $2^m$ konumdan birindedir. Bir kuantum makinesinin bunların her biri için bir genliği vardır.

## Durumlar

::: definition def:bqpc-state (Kübitler ve durumlar) {lean="none: the states are unit vectors in a real space with the words as a basis; Mathlib has no quantum states"}
$m \geq 0$ olsun. *$m$ kübitin bir durumu* şu biçimde bir vektördür:
$$ \lvert \psi \rangle = \sum_{x \in \{0, 1\}^m} a_x \lvert x \rangle , \qquad a_x \in \mathbb{R} , \qquad \sum_x a_x^2 = 1 . $$ {#eq:bqpc-state}
Burada $2^m$ tane $\lvert x \rangle$ vektörü, her $x$ kelimesi için bir taban vektörü olmak üzere, $\mathbb{R}^{2^m}$ uzayının standart tabanıdır. $a_x$ sayısı $x$'in *genliğidir*. Kelimelerin $j$ numaralı harfi $j$ numaralı *kübite* aittir.
:::

Demek ki bir **kuantum durumu** (quantum state), uzunluğu $1$ olan bir vektördür ve bir **kübit** (qubit), kelimelerin $m$ yerinden biridir. $\lvert \cdot \rangle$ işareti bir vektörü gösterir ve başka bir anlamı yoktur. Bu bölümde $\langle x, y \rangle$ hâlâ bir kelime ikilisinin kodudur. İki durumun iç çarpımını bir noktayla yazarız: $\lvert \psi \rangle \cdot \lvert \varphi \rangle = \sum_x a_x b_x$.

Bir kübitin durumu, bir $\alpha$ açısı için $\cos \alpha \, \lvert 0 \rangle + \sin \alpha \, \lvert 1 \rangle$'dir. Demek ki bu durumlar bir çember oluşturur. Fizik karmaşık genlikler kullanır. Bölümün sonunda gerçek sayıların yeterli olduğunu görürüz.

## Ölçümler

$\lvert \psi \rangle$'nin bütün kübitlerini *ölçmek*, $a_x^2$ olasılıkla $x$ sonucunu verir. @eq:bqpc-state gereğince bu sayıların toplamı $1$'dir. Çoğu zaman kübitlerin yalnızca bazılarına bakarız.

::: definition def:bqpc-measurement (Bazı kübitlerin ölçümü) {lean="none: Mathlib has no quantum measurements"}
$\lvert \psi \rangle$, $m$ kübitin genlikleri $a_{uv}$ olan bir durumu olsun; burada $u$ ilk $k$ harften, $v$ ise öbürlerinden oluşur. İlk $k$ kübitin bir **kuantum ölçümü** (quantum measurement) ya da kısaca *ölçümü*, $u \in \{0, 1\}^k$ sonucunu şu olasılıkla verir:
$$ p(u) = \sum_v a_{uv}^2 . $$
$u$ sonucundan sonra durum $\frac{1}{\sqrt{p(u)}} \sum_v a_{uv} \lvert uv \rangle$'dir. $p(u) = 0$ olan bir sonuç ortaya çıkmaz ve ondan sonra bir durum yoktur. Aynı tanım, $k$ kübitin başka her seçimi için de geçerlidir.
:::

@fig:bqpc-measure kuralı iki kübit için gösterir. Ölçüm, vektörün bir parçasını seçer ve onu $1$ uzunluğuna uzatır. Önce bazı kübitleri, sonra öbürlerini ölçersek, her $x$ kelimesinin olasılığı, hepsini bir kerede ölçtüğümüzde olduğu gibi $a_x^2$'dir. Çünkü $p(u) > 0$ ise $p(u) \cdot a_{uv}^2 / p(u) = a_{uv}^2$'dir. $p(u) = 0$ ise bütün $a_{uv}$'ler $0$'dır.

::: figure fig:bqpc-measure {fig=d14-bqpc-measure width=1}
$\frac{1}{\sqrt{10}} (2 \lvert 00 \rangle + \lvert 01 \rangle - \lvert 10 \rangle + 2 \lvert 11 \rangle)$ durumunun birinci kübitinin ölçümü. Çubuklar genliklerdir. Sonuç iki çubuğu seçer ve ikisi de $\sqrt{p}$'ye bölünür.
:::

$\lvert \psi \rangle$ ve $- \lvert \psi \rangle$ durumlarının olasılıkları bütün ölçümler için aynıdır. Doğrusal bir dönüşüm ortak işareti korur, dolayısıyla sonraki hiçbir adım bir fark göstermez. Tek bir genliğin işareti ise farklıdır: etkisini @ex:bqpc-two-steps içinde gördük.

## Çarpımlar ve dolanık durumlar

$\lvert \psi \rangle$, $k$ kübitin genlikleri $a_u$ olan bir durumu, $\lvert \varphi \rangle$ de başka $l$ kübitin genlikleri $b_v$ olan bir durumu olsun. İki grubun birbiriyle ilgisi yoksa, birlikte şu *çarpım durumundadırlar*:
$$ \lvert \psi \rangle \lvert \varphi \rangle = \sum_{u, v} a_u b_v \lvert uv \rangle . $$ {#eq:bqpc-product}
$\sum_{u,v} a_u^2 b_v^2 = 1$ olduğundan uzunluğu $1$'dir. Kelimeler için bu, $\lvert u \rangle \lvert v \rangle = \lvert uv \rangle$ verir. İki grubun $u$ ve $v$ sonuçları, $a_u^2 b_v^2$ olasılıklarıyla, bağımsızdır. İç çarpımlar çarpılır:
$$ \lvert \psi \rangle \lvert \varphi \rangle \cdot \lvert \psi' \rangle \lvert \varphi' \rangle = \bigl( \lvert \psi \rangle \cdot \lvert \psi' \rangle \bigr) \bigl( \lvert \varphi \rangle \cdot \lvert \varphi' \rangle \bigr) . $$ {#eq:bqpc-product-dot}

İki kübit grubunun, birinci grubun bir durumu ile ikinci grubun bir durumunun çarpımı olmayan bir durumuna **dolanık durum** (entangled state) denir.

::: example ex:bqpc-entangled (Çarpım olmayan bir durum)
$\lvert \beta \rangle = \frac{1}{\sqrt2} (\lvert 00 \rangle + \lvert 11 \rangle)$ olsun. Bunun, genlikleri $a_0, a_1$ ve $b_0, b_1$ olan bir çarpım olduğunu varsayalım. $01$ kelimesinin genliği $a_0 b_1 = 0$'dır, dolayısıyla $a_0 = 0$ ya da $b_1 = 0$ olur. Ama o zaman $a_0 b_0 = 0$ ya da $a_1 b_1 = 0$ olur; oysa iki çarpım da $\frac{1}{\sqrt2}$ olmalıdır. Demek ki $\lvert \beta \rangle$ dolanıktır.

Birinci kübitin bir ölçümü $0$ ya da $1$'i $\frac12$ olasılıkla verir. $0$ sonucundan sonra durum $\lvert 00 \rangle$, $1$ sonucundan sonra $\lvert 11 \rangle$'dir. İkinci kübitin daha sonraki bir ölçümü her zaman birincininkiyle aynı biti verir.
:::

## Kopya yok

Bir program bir değişkeni kopyalayabilir. Durumları kopyalayan sabit bir doğrusal dönüşüm arıyoruz. Sonraki kısmın kapıları, her vektörün uzunluğunu koruyan doğrusal dönüşümlerdir ve bunlar matrisi ortogonal olan dönüşümlerdir. Demek ki kapıların bir çarpımı bu türdendir. Dönüşüm, sabit bir durumda başlayan ve herhangi bir durumda bitebilen başka kübitler de kullanabilir.

::: proposition prop:bqpc-no-cloning (Kopyalanamazlık) {lean="none: Mathlib has no quantum states; @exr:bqpc-lean states a case for matrices"}
$m \geq 1$ ve $r \geq 0$ olsun. $U$, $2m + r$ kübitin uzayı üzerinde matrisi ortogonal olan bir doğrusal dönüşüm olsun ve $\lvert e \rangle$, $m + r$ kübitin bir durumu olsun. $\lvert \psi \rangle$ ve $\lvert \varphi \rangle$, $m$ kübitin iki durumu olsun ve
$$ U \, \lvert \psi \rangle \lvert e \rangle = \lvert \psi \rangle \lvert \psi \rangle \lvert g \rangle , \qquad U \, \lvert \varphi \rangle \lvert e \rangle = \lvert \varphi \rangle \lvert \varphi \rangle \lvert h \rangle $$ {#eq:bqpc-clone}
eşitlikleri, $r$ kübitin bazı $\lvert g \rangle$ ve $\lvert h \rangle$ durumları için sağlansın. O zaman $\lvert \psi \rangle = \pm \lvert \varphi \rangle$ olur ya da iki durum ortogonaldir.
:::

Bu, W. K. Wootters ve W. H. Zurek'in **kopyalanamazlık teoremi**dir (no-cloning theorem) [@wootterszurek1982].

::: proof
$s = \lvert \psi \rangle \cdot \lvert \varphi \rangle$ ve $t = \lvert g \rangle \cdot \lvert h \rangle$ olsun. Ortogonal bir matris iç çarpımları korur. Bu yüzden iki eşitliğin iç çarpımını alır ve her iki tarafta @eq:bqpc-product-dot eşitliğini kullanırız. Sol taraflar $s \cdot \lvert e \rangle \cdot \lvert e \rangle = s$, sağ taraflar $s^2 t$ verir. $s \neq 0$ ise $s t = 1$ olur. Cauchy-Schwarz eşitsizliği (@thm:orth-cauchy-schwarz) gereğince $|s| \leq 1$ ve $|t| \leq 1$'dir, dolayısıyla $|s| = 1$ olur. Uzunluğu $1$ olan iki vektör için bu, $\lvert \psi \rangle = \pm \lvert \varphi \rangle$ demektir: $s = \pm 1$ ile $\bigl| \lvert \psi \rangle - s \lvert \varphi \rangle \bigr|^2 = 1 - 2 s^2 + s^2 = 0$ olur.
:::

Demek ki böyle hiçbir dönüşüm hem $\lvert 0 \rangle$'ı hem de $\frac{1}{\sqrt2} (\lvert 0 \rangle + \lvert 1 \rangle)$'i kopyalamaz. Taban durumlarının kopyaları mümkündür. $\oplus$, $2$ modülüne göre toplam olmak üzere, $\lvert a \rangle \lvert b \rangle \mapsto \lvert a \rangle \lvert a \oplus b \rangle$ dönüşümü $b = 0$ ise $a \in \{0, 1\}$'i kopyalar. Doğrusaldır, dolayısıyla $\frac{1}{\sqrt2} (\lvert 0 \rangle + \lvert 1 \rangle) \lvert 0 \rangle$'ı iki kopyaya değil, dolanık $\lvert \beta \rangle$ durumuna gönderir.

::: check chk:bqpc-qubits
1. @fig:bqpc-measure içindeki durumda ikinci kübiti ölçün. Olasılıklar nedir ve $1$ sonucundan sonra durum nedir?
2. $\frac{1}{\sqrt2} (\lvert 00 \rangle - \lvert 01 \rangle)$ dolanık mıdır?
3. @eq:bqpc-clone içinde $\lvert \psi \rangle$ ve $\lvert \varphi \rangle$ iki farklı taban durumu olsun. İspat $t$ hakkında ne söyler?
:::
