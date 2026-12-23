---
title: Sınırlı tablo
source: content/F5-computability/14-time/05-pnp-cook-levin.md
source_hash: "60085f13"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Church teoremi bir çalışmayı birinci mertebeden bir cümle olarak yazdı (@prop:rice-tableau-sentence). Adım sayısına bir $T$ sınırı konunca bir önerme formülü yeter. Bu, D12'nin tablosudur (@def:ckl-tableau); burada tek yönlü makineler için kurulur (@thm:turm-one-way).

$M$, $g = |\Gamma| \ge 2$ şerit simgeli ve $q = |Q|$ durumlu tek yönlü bir makine olsun. *Hücre simgesi*, ya $(\mathord{-}, a)$ yani kafanın olmadığı bir hücre, ya da $(p, a)$ yani kafanın $p$ durumunda üzerinde olduğu bir hücredir. Bunlardan $s = g(q + 1)$ tane vardır. $\delta(p, a)$ tanımsızsa $(p, a)$ *durduran* simgedir. $T$ adımda kafa yalnızca $0, \dots, T$ hücrelerini ziyaret eder.

*Yerel kural* $f$, en çok bir hücrede kafa varken, $x - 1$, $x$ ve $x + 1$ hücrelerinin $l$, $c$ ve $r$ simgelerinden $x$ hücresinin bir adım sonraki simgesini verir. $0$ hücresinin $l$'si, $T$ hücresinin $r$'si yoktur.

1. $c = (p, a)$ durduran simgeyse $f = c$ olur. $0$ hücresinde $\delta(p, a) = (b, \mathrm{L}, p')$ ise $f = (p', b)$ olur. Aksi hâlde $\delta(p, a) = (b, D, p')$ için $f = (\mathord{-}, b)$ olur.
2. $c = (\mathord{-}, a)$ ve $\delta(p, e) = (b, \mathrm{R}, p')$ olacak biçimde $l = (p, e)$ ise $f = (p', a)$ olur.
3. $c = (\mathord{-}, a)$ ve $\delta(p, e) = (b, \mathrm{L}, p')$ olacak biçimde $r = (p, e)$ ise $f = (p', a)$ olur.
4. Diğer bütün durumlarda $f = c$ olur.

::: theorem thm:pnp-bounded-tableau (Sınırlı tablo) {lean="none: the proof builds the tableau formula of a run, and it is long"}
$u$ bir kelime, $m \ge 0$ ve $T \ge 1$ olsun ve $|u| + m \le T + 1$ olsun. $\varphi$, her $0 \le t, x \le T$ ve her hücre simgesi $\sigma$ için bir $z_{t, x, \sigma}$ değişkeni olan ve şu tümceleri içeren CNF formülü olsun.

(a) Her $t$ ve $x$ için: $\bigvee_{\sigma} z_{t, x, \sigma}$ tümcesi ve $\sigma \ne \tau$ için $\neg z_{t, x, \sigma} \vee \neg z_{t, x, \tau}$ tümceleri.

(b) Her $x$ için: $x < |u|$ ise $u_x$'i, $x \ge |u| + m$ ise $\sqcup$ simgesini taşıyan $\sigma$ ile $z_{0, x, \sigma}$ birim tümcesi; aksi hâlde $\sigma_i$, $i$'yi taşımak üzere $z_{0, x, \sigma_0} \vee z_{0, x, \sigma_1}$. Bu simgeler $0$ hücresinde $q_0$'ı taşır, başka yerde kafa taşımaz.

(c) Her $t < T$, her $x$ ve en çok bir kafa içeren her $(l, c, r)$ üçlüsü için: $\neg z_{t, x - 1, l} \vee \neg z_{t, x, c} \vee \neg z_{t, x + 1, r} \vee z_{t + 1, x, f(l, c, r)}$; $x = 0$ için $l$ olmadan, $x = T$ için $r$ olmadan.

(d) Bütün $x$ ve bütün durduran $\sigma$ üzerinden $\bigvee z_{T, x, \sigma}$ tümcesi.

O hâlde $\varphi$ ancak ve ancak bir $y \in \{ 0, 1 \}^m$ için $M$, $u y$ üzerinde $T$ adım içinde duruyorsa sağlanabilirdir.
:::

::: proof
Bir $y$ kelimesi için $h$, $M$'nin $u y$ üzerindeki adım sayısı olsun; durmuyorsa $h = \infty$ olsun. $R_t$, $\min(t, h)$ adım sonra $0, \dots, T$ hücrelerindeki hücre simgelerinin satırı olsun. Değişmez şudur: $R_t$'nin tek bir kafası vardır ve bu kafa $\min(t, h)$'den küçük ya da eşit bir hücrededir. Her adım kafayı en çok bir hücre kaydırır. İddiamız şudur: $t < T$ için $f$, $R_t$'nin pencerelerini $R_{t + 1}$'e eşler. $t \ge h$ ise 1. ve 4. durumlar her hücreyi kopyalar. $t < h$ ise kafa $t \le T - 1$ olan bir hücrededir. 1. durum ya terk edilen hücreyi yazar ya da kafayı $0$ hücresinde tutar, 2. ve 3. durumlar onu kaydırır, 4. durum geri kalanı kopyalar. $T + 1$ hücresi hiçbir zaman kafa taşımaz, bu yüzden $x = T$ için eksik $r$ hiçbir şey kaybettirmez.

$h \le T$ ise $z_{t, x, \sigma}$ değişkenini ancak ve ancak $R_t$'nin $x$ hücresi $\sigma$ ise doğru yapın. O zaman (a) ve (b) sağlanır, (c) iddia gereğince sağlanır, (d) de $R_T$ durma konfigürasyonu olduğu için sağlanır. Tersine, bir atama $\varphi$'yi sağlasın. (a) gereğince her satırın her hücresinde tek bir simge vardır. (b) gereğince $0$. satır, $|u|, \dots, |u| + m - 1$ hücrelerinde taşıdığı $y$ kelimesi için $R_0$'dır. $t$ üzerinde tümevarımla $t$. satır $R_t$'dir: pencereleri değişmez gereğince en çok bir kafa taşır, bu yüzden (c) iddia gereğince $t + 1$. satırın $R_{t + 1}$ olmasını zorlar. (d) gereğince $R_T$ durduran bir simge taşır. $h > T$ olsaydı $R_T$, $T$ adım sonraki konfigürasyon olurdu ve kafası, $\delta$'da satırı olan bir simgenin üzerinde bulunurdu. Dolayısıyla $h \le T$.
:::

::: proposition prop:pnp-tableau-size (Tablonun boyutu) {lean="none: the statement uses the tableau formula, which this library has not stated yet"}
@thm:pnp-bounded-tableau içindeki $\varphi$ formülünün $(T + 1)^2 s$ değişkeni ve
$$ N = (T + 1)^2 \Bigl( 1 + \frac{s(s - 1)}{2} \Bigr) + (T + 1) + T \bigl( 2 g^2 (1 + 2q) + (T - 1) g^3 (1 + 3q) \bigr) + 1 $$ {#eq:pnp-tableau-count}
tümcesi vardır ve $N \le (T + 1)^2 \bigl( s^2 + g^3 (1 + 3q) \bigr)$ olur.
:::

::: proof
Dört terim sırasıyla (a), (b), (c) ve (d)'yi sayar. (c)'de $0$ ve $T$ hücrelerinin ikilileri vardır: kafasız $g^2$, kafalı $2 q g^2$. Diğer $T - 1$ hücrenin üçlüleri vardır: $g^3 + 3 q g^3$. Sınır için $1 + s(s - 1)/2 \le s^2 / 2$ ve $T(T - 1) \le (T + 1)^2$ olur. $T \le (T + 1)^2 / 4$ ve $T + 2 \le 3(T + 1)^2 / 4 \le (T + 1)^2 g^2 q^2 / 2$ olduğundan kalan terimler en çok $(T + 1)^2 s^2 / 2$ eder.
:::

Bu, CNF-SAT'ın NP-tam olduğunu söyleyen Cook-Levin teoremini ispatlar (@thm:ckl-cook-levin). CNF-SAT, sertifikası bir sağlayan atama olmak üzere NP içindedir. $A \in \mathrm{NP}$ olsun; $M$ ve $p$, @prop:pnp-np-sigma-one ispatındaki gibi olsun, yani $M$, $x \# y$ üzerinde $p(|x|)$ adım içinde durur ya da hiç durmaz. @thm:turm-one-way teoreminin 2. maddesi gereğince $M$ tek yönlü olabilir. $|x| = n$ için $u = x \#$, $m = p(n)$ ve $T = n + 1 + p(n)$ alın. O zaman ancak ve ancak $\varphi$ sağlanabilirse $x \in A$ olur. $O(T^2)$ tümcesinin her biri en çok $s$ literal içerir; en çok $(T + 1) s$ literalli (d) hariçtir. Bu yüzden $x \mapsto \varphi$ polinom zamanlı bir indirgemedir.

D12'nin yasal pencereleri (@def:ckl-window), (c) tümceleridir.

::: algorithm alg:pnp-tableau (Sınırlı tabloyu yazmak)
Girdi: tek yönlü bir $M$ makinesi, bir $u$ kelimesi, serbest hücrelerin sayısı $m$ ve $|u| + m \le T + 1$ olan $T \ge 1$.

1. $z_{t, x, \sigma}$ değişkenlerini numaralayın ve (a), (b) ve (d) tümcelerini yazın.
2. Her $t < T$, her $x$ ve en çok bir kafa içeren her $(l, c, r)$ penceresi için $f(l, c, r)$'yi hesaplayın ve (c) tümcesini yazın.
:::

`Build` formülü yazar, `Solve` ise DPLL'yi çalıştırır (@alg:bool-dpll). Örneğimiz, sağa giden ve her $1$'de $E$ ile $O$ durumları arasında geçiş yapan tek yönlü Parity makinesidir. Boşluk simgesinde $E$ sonsuza dek ilerler, $O$ ise sola giderek durma durumu $H$'ye geçer. Böylece $w$ üzerinde ancak ve ancak $w$'nin tek sayıda $1$'i varsa durur ve bunu $|w| + 1$ adımda yapar. Burada $g = 3$, $q = 3$ ve $s = 12$ olur (@fig:pnp-tableau, @fig:pnp-clauses).

::: figure fig:pnp-tableau {fig=f5-pnp-tableau width=1.0}
Parity'nin $1011$ üzerindeki $R_0, \dots, R_5$ satırları, $0, \dots, 5$ hücrelerinde, kafadaki durumla birlikte. Çalışma $5$ adım sonra $H$'de durur, bu yüzden (d) tümcesi sağlanır.
:::

::: figure fig:pnp-clauses {fig=f5-pnp-clauses width=1.0}
@fig:pnp-tableau içindeki $x = 1$ hücresi. $t = 1$ penceresinde $l = (\mathord{-}, 1)$, $c = (O, 0)$ ve $r = (\mathord{-}, 1)$ vardır ve yerel kural $2$. satırda $(\mathord{-}, 0)$ verir. Her hücrenin $67$ tane (a) tümcesi, her iç hücrenin bir adım için $270$ tane (c) tümcesi vardır; $0$ ve $T$ hücrelerinde $63$ tane vardır.
:::

$u$ boş, $m = 4$ ve $T = 5$ iken formülün $432$ değişkeni ve $8449$ tümcesi vardır, DPLL $y = 1110$'u $9$ çağrıda bulur. Aynı durum için D12'nin tablosunun $540$ değişkeni ve $11\,653$ tümcesi vardır; `TestD12`, iki formülün de uzunluğu $4$ olan $16$ kelimenin hepsinde çalışmayla uyuştuğunu kontrol eder.

::: check chk:pnp-cook-levin
1. İki kafa içeren pencereler neden (c)'nin dışında bırakılmıştır?
2. $T = 2$ iken Parity için formülün kaç değişkeni vardır?
3. Yukarıdaki @thm:ckl-cook-levin ispatı neden $p(|x|)$ adım içinde duran ya da hiç durmayan bir makineye ihtiyaç duyar?
:::
