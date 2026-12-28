---
title: Makinelerden devrelere
source: content/D14-computational-complexity/06-circuits/03-ckts-machines.md
source_hash: "9b34a61a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Birden fazla şeritli bir makine

@lem:ckts-table, $t$ adımı $O(t^2)$ kapıya çevirir, oysa bir adımda yalnızca kafaların altındaki hücreler değişir. @sec:npcr-short kısmındaki zaman çizelgesi, bütün öbür hücrelerin kopyalanmasını önler.

::: theorem thm:ckts-from-machines (Makinelerden devreler) {lean="none: Mathlib has neither machines with several tapes nor Boolean circuits"}
$T(n) \geq n + 1$ ve $A \in \mathrm{DTIME}(T)$ olsun. O zaman $A$'ya $O(T(n) \log T(n))$ kapılı bir devre ailesi karar verir.
:::

Burada, @def:tihi-dtime tanımındaki gibi, $\log m$ en az $1$ demektir.

::: proof
$A$'ya $c \, T$ zamanında karar veren bir makine, $\delta_0 = \delta_1$ olan nondeterministik bir makinedir. $Z$, bu makine için @lem:npcr-timetable içindeki makine olsun. $n$'yi sabitleyin ve $L$, $Z$'nin ilk $c \, T(n)$ turdaki adımlarının sayısı olsun. O zaman $L = O(T(n) \log T(n))$ olur ve $L$ adımdan sonra $Z$'nin durumu cevabı tutar. $s = 1, \dots, L + 1$ için $K_s$, $Z$'nin $s$ adımından önceki, $w$ bitle kodlanmış anlık görüntüsü olsun: durum ve kafaların altındaki semboller.

Kafaların $s$ adımından önceki konumları yalnızca $n$ ve $s$'ye bağlıdır. $i = 1, 2$ için $p_i(s) < s$, $s$'den önce $i$. çalışma kafasının aynı hücrede bulunduğu son adım olsun. O zaman $K_s$, en çok $3w + 1$ bitin bir fonksiyonudur:

1. durum $K_{s-1}$'in bir fonksiyonudur;
2. $i$. çalışma sembolü, $Z$'nin $p_i(s)$ adımında yazdığıdır, dolayısıyla $K_{p_i(s)}$'nin bir fonksiyonudur; böyle bir adım yoksa boşluktur;
3. girdi sembolü, sabit bir $j$ ile bir $x_j$ harfi ya da boşluktur.

$K_1$ anlık görüntüsü $x_1$'in bir fonksiyonudur, $n = 0$ için ise sabittir. Demek ki öyle bir $b$ sabiti vardır ki en çok $b$ kapı, $K_s$'yi daha önceki anlık görüntülerden ve girdiden hesaplar. En çok $b$ kapı daha $K_{L+1}$ içindeki cevabı okur. Devrenin en çok $b (L + 2)$ kapısı vardır.
:::

Teorem $T$'nin kurulabilir olmasını istemez, çünkü bir devrenin yalnızca var olması gerekir. Devreleri yazan bir makine $T(n)$'yi bilmek zorundadır.

::: example ex:ckts-snapshots (Üç adımlı bir makine)
Bir makine, uzunluğu $3$ olan bir $x$ kelimesini ancak ve ancak $x_2 = 1$ ve $x_1 = x_3$ ise kabul ediyor. $1$ adımında $x_1$'i çalışma şeridine yazar ve çalışma kafasını sağa götürür. $2$ adımında $x_2$'yi durumunda tutar ve çalışma kafasını geri götürür. $3$ adımında $x_3$'ü ve saklanmış $x_1$'i görür ve karar verir.

Demek ki $K_3$'e $K_2$'den durum, $p(3) = 1$ olduğundan $K_1$'den çalışma sembolü ve $x_3$ harfi gerekir (@fig:ckts-snapshots). Anlık görüntüler burada gerekmeyen birçok şey içerir ve bütün devre iki kapıya iner: $x_2 \wedge (x_1 \leftrightarrow x_3)$.
:::

::: figure fig:ckts-snapshots {fig=d14-ckts-snapshots width=0.85}
@ex:ckts-snapshots içindeki makinenin devresi. Her anlık görüntü; bir önceki anlık görüntüden, çalışma kafasının aynı hücrede olduğu son anlık görüntüden ve girdinin bir harfinden hesaplanır.
:::

::: corollary cor:ckts-lower-bound (Devreler için alt sınırlar sınıfları ayırır) {lean="none: Mathlib has no Boolean circuits"}
$\mathrm{P} \subseteq \mathrm{P/poly}$. $\mathrm{NP}$ içindeki en az bir küme $\mathrm{P/poly}$ içinde değilse $\mathrm{P} \neq \mathrm{NP}$ olur.
:::

@prop:ckts-closure gereğince bu küme için $\mathrm{SAT}$'ı alabiliriz. “Uzunluğu $n$ olan $x$ formülü sağlanabilir mi” fonksiyonu, her $n$ için makinesiz ve zamansız, sonlu bir nesnedir. Devreler için alt sınırlar aramanın bir nedeni buydu.

## Devre değeri problemi

::: definition def:ckts-cvp (Devre değeri problemi, P-tam) {lean="none: Mathlib has no Boolean circuits and no space classes"}
$C$, $|x|$ girdili ve tek çıktılı bir devrenin kodu olmak ve $C(x) = 1$ olmak üzere bütün $\langle C, x \rangle$'lerin $\mathrm{CVP}$ kümesine **devre değeri problemi** (circuit value problem) denir. $B \in \mathrm{P}$ ise ve her $A \in \mathrm{P}$ için $A \leq_{\ell} B$ ise, $B$ kümesine **P-tam** (P-complete) denir.
:::

İndirgemeler logaritmik alanda çalışır (@def:spcx-log-reduction), çünkü $\leq_p$ ile $\mathrm{P}$ içinde $\emptyset$ ve $\{0, 1\}^*$ dışındaki her küme tam olurdu.

::: theorem thm:ckts-cvp (Devre değeri problemi P-tamdır) {lean="none: Mathlib has no Boolean circuits and no space classes"}
$\mathrm{CVP}$ P-tamdır. Demek ki ancak ve ancak $\mathrm{P} = \mathrm{L}$ ise $\mathrm{CVP} \in \mathrm{L}$ olur ve ancak ve ancak $\mathrm{P} = \mathrm{NL}$ ise $\mathrm{CVP} \in \mathrm{NL}$ olur.
:::

::: proof
Bir makine, bir devrenin değerini kapı kapı polinom zamanda hesaplar, dolayısıyla $\mathrm{CVP} \in \mathrm{P}$ olur. $A \in \mathrm{P}$ olsun. F5'teki türden tek şeritli bir makine, uzunluğu $n$ olan kelimelerde $A$'ya en çok $t = n^k + k$ adımda karar verir. İndirgeme, @lem:ckts-table içindeki devreyle $x$'i $\langle C_{n,t}, x \rangle$'e gönderir. Kod $O(\log (n + t)) = O(\log n)$ alanda hesaplanır; burada $1^n$ ve $1^t$ kelimelerinin yerini $n$'ye ve $t$'ye kadar sayan sayaçlar alır. Sonra makine $x$'i kopyalar. Son iddia @prop:spcx-log-composition önermesinden çıkar, çünkü $\mathrm{L} \subseteq \mathrm{NL} \subseteq \mathrm{P}$'dir.
:::

İspat, daha büyük olan devreyi bilerek kullanır. Zaman çizelgesi, küçük devrenin bir kapısını $\log T$'ye göre polinom zamanda verir. Bu, alanı $O(\log T)$ ile sınırlamaz. Tabloda bir kapının numarası, satırı ve sütunu cinsinden basit bir ifadedir.

## Paraların yerine bir üreteç

Para atan bir makinenin bir $x$ kelimesi ve rastgele bir $r$ kelimesi vardır. $r$ yerine $G(u)$ koymak istiyoruz; burada $u$ *tohumu* bütün tohumları deneyebileceğimiz kadar kısadır. Makine farkı görmemelidir. Sabit bir $x$ için $r \mapsto M(x, r)$ dönüşümü bir devredir ve $x$'e bir tavsiyeye bağlı olduğu gibi bağlıdır. Bu yüzden hiçbir küçük devrenin farkı görmemesini isteriz.

::: proposition prop:ckts-generator (Bir üreteç paraları ortadan kaldırır) {lean="none: Mathlib has neither circuits nor machines with coins"}
$c, n_0 \geq 1$ tam sayılar olsun ve her $n \geq 1$ için $G_n \colon \{0, 1\}^{s(n)} \to \{0, 1\}^n$ bir fonksiyon olsun. Şunları varsayalım:

1. $s(n) \leq c \log n + c$ olur ve bir makine $1^n$'den $1^{s(n)}$'yi, $1^n$ ve $u$'dan $G_n(u)$'yu $n$'ye göre polinom zamanda hesaplar;
2. her $n \geq n_0$ için ve $n$ girdili, en çok $n$ kapılı her $C$ devresi için
$$ \Bigl| \Pr_{u} \bigl[ C(G_n(u)) = 1 \bigr] - \Pr_{r} \bigl[ C(r) = 1 \bigr] \Bigr| \leq \frac{1}{10} , $$ {#eq:ckts-generator}
burada $u$, $\{0, 1\}^{s(n)}$ içinde ve $r$, $\{0, 1\}^n$ içinde düzgün dağılımlıdır.

O zaman $\mathrm{BPP} = \mathrm{P}$ olur.
:::

::: proof
$A \in \mathrm{BPP}$ olsun ve $M$, bunun için $p(n)$ para kullanan bir makine olsun (@def:bppr-machine, @def:bppr-classes). $|r| = p(|x|)$ olan ve $M(x, r)$'nin kabul ettiği bütün $\langle x, r \rangle$'lerin kümesi $\mathrm{P}$ içindedir. Böylece @lem:ckts-table gereğince öyle bir $q$ polinomu vardır ki en çok $q(n)$ kapılı bir devre, $|x| = n$ için, $M(x, r)$ cevabını $x$ ve $r$'den hesaplar. $x$'i sabitleyin, yani $x$ için olan girdilerin yerine sabitler koyun. Bu, en çok $q(n)$ kapılı ve girdileri $r$ olan bir devre verir.

$m = \max(q(n), p(n), n_0, 1)$ olsun. Bu devreyi, ilk $p(n)$ girdisi dışındakileri göz ardı eden $m$ girdili bir devre olarak görürüz. En çok $m$ kapısı vardır, dolayısıyla @eq:ckts-generator onun için $n$ yerine $m$ ile geçerlidir. Deterministik bir makine bütün $u \in \{0, 1\}^{s(m)}$ tohumlarının üzerinden geçer. Her biri için $M(x, r)$'yi çalıştırır; burada $r$, $G_m(u)$'nun ilk $p(n)$ harfinden oluşur. Çalıştırmaların yarısından fazlası kabul ederse kabul eder.

$x \in A$ ise bütün $r$'lerin en az $\frac23$'ü kabule götürür, dolayısıyla tohumların en az $\frac23 - \frac1{10} = \frac{17}{30} > \frac12$'si kabule götürür. $x \notin A$ ise bunlar tohumların en çok $\frac13 + \frac1{10} = \frac{13}{30} < \frac12$'sidir. Tohumların sayısı $m$'ye göre, $m$ de $n$'ye göre polinomdur. Demek ki $A \in \mathrm{P}$ olur.
:::

Koşuldaki devrelerin yalnızca $n$ kapısı olabilir. Bu yeter, çünkü $M$'nin ihtiyaç duyduğundan daha uzun bir kelime kullanabiliriz.

Böyle üreteçler nereden gelir? N. Nisan ve A. Wigderson tek bir zor fonksiyonun yettiğini buldu. Tohumun harflerinin, herhangi ikisinin yalnızca az sayıda ortak harfi olan $n$ alt kümesini alın. $G_n(u)$'nun $i$. harfi, zor fonksiyonun $u$'nun $i$. alt kümedeki harflerinde aldığı değerdir. Buna **Nisan-Wigderson üreteci** (Nisan-Wigderson generator) denir. Teoremi ispatsız veriyoruz [@nisanwigderson1994].

::: theorem thm:ckts-nisan-wigderson (Nisan ve Wigderson) {lean="none: stated only; Mathlib has no Boolean circuits"}
$A \in \mathrm{E}$ ve $\varepsilon > 0$ olsun. Bütün büyük $n$'ler için, $n$ girdili ve en çok $2^{\varepsilon n}$ kapılı her devrenin, uzunluğu $n$ olan en çok $\bigl( \frac12 + 2^{-\varepsilon n} \bigr) 2^n$ tane $x$ kelimesi için “$x \in A$” sorusuna doğru cevap verdiğini varsayalım. O zaman @prop:ckts-generator içindeki özellikleri taşıyan bir üreteç vardır. Demek ki $\mathrm{BPP} = \mathrm{P}$ olur.
:::

Burada fonksiyon girdilerin çoğu için zordur. R. Impagliazzo ve Wigderson bunun yerine en kötü girdi üzerinde bir koşul koydu [@impagliazzowigderson1997].

::: theorem thm:ckts-impagliazzo-wigderson (Impagliazzo ve Wigderson) {lean="none: stated only; Mathlib has no Boolean circuits"}
$A \in \mathrm{E}$ ve $\varepsilon > 0$ olsun. Bütün büyük $n$'ler için, uzunluğu $n$ olan kelimelerde $A$'ya karar veren her devrenin $2^{\varepsilon n}$'den fazla kapısı olduğunu varsayalım. O zaman $\mathrm{BPP} = \mathrm{P}$ olur.
:::

“Bütün büyük $n$'ler için” sözü önemlidir. Koşul yalnızca sonsuz sayıda $n$ için sağlanıyorsa, üretecin yalnızca sonsuz sayıda uzunluk için iyi olduğunu biliriz ve @prop:ckts-generator öbürleri için kullanılamaz. Bu kitap, koşulu $\mathrm{E}$ içindeki hiçbir küme için ispatlamaz. Sonraki kısım yalnızca, fonksiyonların çoğunun bu kadar kapı gerektirdiğini gösterir.

::: check chk:ckts-machines
1. @ex:ckts-snapshots içinde $K_1$, $K_2$ ve $K_3$ hangi harflere bağlıdır?
2. $\frac{1}{10}$ yerine $\frac16$ konursa @prop:ckts-generator önermesinin ispatı neden geçersiz olur? $M$'nin hatası önce küçültülürse hangi sabitler işe yarar?
3. Bir üreteç için $2$'nin kuvvetlerinde $s(n) = 3 \log n$'dir. $m = 1024$ için @prop:ckts-generator içindeki makine kaç çalıştırma yapar?
:::
