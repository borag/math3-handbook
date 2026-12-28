---
title: Taahhütler
source: content/C9-cryptography/09-zero-knowledge/03-zkpf-commitments.md
source_hash: "cb85ec66"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çizge izomorfizması ispatı, $G_0$'ın bir $H$ kopyası tek başına hiçbir şey göstermediği için işler. Önermelerin çoğunun böyle bir kopyası yoktur. Onlar için ispatlayıcının bir cevabı şimdi sabitleyip sonra göstermesini sağlayan bir yola ihtiyacı vardır; öyle ki doğrulayıcı onu o ana kadar okuyamasın, ispatlayıcı da sonradan değiştiremesin. Kâğıt üzerinde bu, kilitli bir kutudur: Peggy Victor'a kutuyu, sonra da anahtarı verir. Kutu mesajı o ana kadar gizler ve Peggy'yi mesaja bağlar.

## Gizleyicilik ve bağlayıcılık

::: definition def:zkpf-commitment (Taahhüt şeması)
Bir **taahhüt şeması** (commitment scheme), verimli algoritmalardan oluşan bir üçlüdür. $\mathrm{Setup}(1^\lambda)$ bir $pk$ açık anahtarı döndürür ve bir kez, dürüst olarak çalıştırılır. $\mathrm{Com}_{pk}(m; r)$, sonlu bir $M_{pk}$ kümesinden bir $m$ mesajının ve sonlu bir $R_{pk}$ kümesinden rastgele bir $r$ kelimesinin deterministik bir fonksiyonudur. $m$ için taahhütte bulunmak üzere, taahhüt eden düzgün dağılımlı bir $r \in R_{pk}$ çeker ve $c = \mathrm{Com}_{pk}(m; r)$ gönderir. $c$'yi açmak için $(m, r)$ gönderir ve alıcı, $c = \mathrm{Com}_{pk}(m; r)$ ise kabul eder. Şemanın ne yapması gerektiğini iki güvenlik oyunu (@def:secd-game) söyler.

1. Gizleyicilik. Meydan okuyan $\mathrm{Setup}$ algoritmasını çalıştırır ve $\mathcal{A}$'ya $pk$'yi verir. Saldırgan $m_0, m_1 \in M_{pk}$ mesajlarını belirtir. Meydan okuyan $b$'yi ve düzgün dağılımlı bir $r$ çeker ve $\mathrm{Com}_{pk}(m_b; r)$ gönderir. Saldırgan bir $b'$ biti döndürür ve avantajı $\lvert \Pr[b' = b] - \frac12 \rvert$'dir.
2. Bağlayıcılık. Meydan okuyan $\mathrm{Setup}$ algoritmasını çalıştırır ve $\mathcal{A}$'ya $pk$'yi verir. Saldırgan, $m \ne m'$ ve $\mathrm{Com}_{pk}(m; r) = \mathrm{Com}_{pk}(m'; r')$ olan $(m, r, m', r')$ döndürürse kazanır. Avantajı kazanma olasılığıdır.

Her verimli saldırganın ilgili oyundaki avantajı ihmal edilebilirse şema hesaplamalı olarak gizleyicidir ya da bağlayıcıdır. $\mathrm{Setup}$ algoritmasının döndürebileceği her $pk$ ve bütün $m_0, m_1$ için $\mathrm{Com}_{pk}(m_0; r)$ ve $\mathrm{Com}_{pk}(m_1; r)$ taahhütlerinin dağılımı aynıysa mükemmel gizleyicidir. $\mathrm{Setup}$ algoritmasının döndürebileceği hiçbir $pk$ için aynı taahhüdün $m \ne m'$ olan iki $(m, r)$, $(m', r')$ açılışı yoksa mükemmel bağlayıcıdır; böyle açılışların var olmasının $pk$ üzerinden olasılığı ihmal edilebilirse istatistiksel olarak bağlayıcıdır.
:::

Alıcı $pk$'yi görür, bu yüzden bağlayıcılık oyunundaki bir saldırgan alıcının bildiği her şeyi bilir. Anahtar dürüst bir kurulumdan gelmelidir: $pk$'yi yapan kişinin bağlayıcılığı bozan bir sır saklayabildiğini göreceğiz. @fig:zkpf-box iki aşamayı ve küçük bir grup için bir şemanın neden iki özelliği de taşıdığını gösterir.

::: figure fig:zkpf-box {fig=c9-zkpf-box width=0.95}
(a) Bir taahhüdün iki aşaması. (b) 23 modülündeki tersinir elemanların $q = 11$ mertebeli alt grubunda, $g = 4$ ve $h = g^3 = 18$ ile Pedersen taahhüdü. 121 $(m, r)$ ikilisinden işaretli 11 tanesi $c = g^5 h^7$'yi açar. Her sütunda bunlardan tek bir tane vardır, bu yüzden $c$ her mesaja eşit ölçüde uyar. İşaretli ikililer $m + 3r \equiv 4 \pmod{11}$ denkliğini çözer ve etiketli iki tanesi 11 modülünde $\log_g h = (5 - 6)/(3 - 7) = 3$ değerini geri verir.
:::

## Pedersen taahhüdü

$\mathrm{Gen}$, @sec:dlgc-assumptions kısmındaki gibi bir grup üretme algoritması olsun: $1^\lambda$ girdisinde mertebesi bir $q$ asalı olan devirli bir $\mathbb{G}$ grubunu ve bir $g$ üretecini döndürür. Aşağıdaki şemaya **Pedersen taahhüdü** (Pedersen commitment) denir [@pedersen1992]: $\mathrm{Setup}$, $\mathrm{Gen}$ algoritmasını çalıştırır ve $\mathbb{G} \setminus \{1\}$ kümesinden düzgün dağılımla $h$ çeker; taahhüt de şudur:
$$ \mathrm{Com}_{pk}(m; r) = g^m h^r , \qquad m, r \in \mathbb{Z}/q\mathbb{Z} . $$ {#eq:zkpf-pedersen}

::: theorem thm:zkpf-pedersen (Pedersen taahhüdü mükemmel gizleyicidir ve ayrık logaritma varsayımı altında bağlayıcıdır)
Pedersen taahhüdü mükemmel gizleyicidir. Bir $\mathcal{A}$ saldırganı bağlayıcılık oyununu $t$ sürede $\varepsilon$ olasılıkla kazansın. O zaman $\mathrm{Gen}$'in gruplarındaki ayrık logaritma problemi için bir algoritma, $t$ artı $\mathbb{G}$ ve $\mathbb{Z}/q\mathbb{Z}$ içinde $O(1)$ işlem sürede, en az $\varepsilon$ olasılıkla başarılı olur. Demek ki $\mathrm{Gen}$ için ayrık logaritmalar zorsa şema hesaplamalı olarak bağlayıcıdır.
:::

::: proof
Gizleyicilik. $h \ne 1$ olan $pk = (\mathbb{G}, q, g, h)$'yi sabit tutun. $q$ asal olduğundan $h$, $\mathbb{G}$'yi üretir; bu yüzden $r \mapsto h^r$, $\mathbb{Z}/q\mathbb{Z}$'den $\mathbb{G}$ üzerine birebir örten bir dönüşümdür ve sabit her $m$ için $r \mapsto g^m h^r$ de öyledir. Dolayısıyla düzgün dağılımlı $r$ için $g^m h^r$ taahhüdü, $m$ ne olursa olsun, $\mathbb{G}$ üzerinde düzgün dağılır. Gizleyicilik oyunundaki iki dağılım eşittir.

Bağlayıcılık. $\mathcal{B}$ algoritması, düzgün dağılımlı bir $a$ için $y = g^a$ olan $(\mathbb{G}, q, g, y)$'yi alır. $y = 1$ ise $0$ döndürür ve bu doğrudur. Aksi hâlde $\mathcal{A}$'ya $pk = (\mathbb{G}, q, g, y)$ verir. $y \ne 1$ verildiğinde $y$ elemanı $\mathbb{G} \setminus \{1\}$ üzerinde düzgün dağılır, bu yüzden $\mathcal{A}$, dağılımı $\mathrm{Setup}$'ınki olan bir anahtar görür ve $\varepsilon$ olasılıkla kazanır. Kazandığında $m \ne m'$ ile, $g^m y^r = g^{m'} y^{r'}$, yani $g^{m - m'} = g^{a(r' - r)}$ olan $r, r'$ döndürür. Bu yüzden şu sağlanır:
$$ m - m' \equiv a (r' - r) \pmod q . $$
$r = r'$ ise $m \equiv m'$ olur, bu ise yanlıştır. Demek ki $r' - r$, $q$ asalı modülünde tersinirdir ve $\mathcal{B}$, $a = (m - m')(r' - r)^{-1} \bmod q$ döndürür. $1/q + (1 - 1/q)\varepsilon \ge \varepsilon$ olasılıkla başarılı olur.
:::

İspat, teoremin söylediğinden fazlasını gösterir. $a = \log_g h$ değerini bilen herkes herhangi bir taahhüdü herhangi bir mesaja açabilir: bir $(m, r)$ açılışından ve yeni bir $m'$ mesajından elde edilen $r' = r + (m - m') a^{-1}$ kelimesi aynı kutuyu açar. $\mathrm{Setup}$'ın dürüst olması bu yüzden gerekir. Taahhütler çarpıma da iyi uyar: $\mathrm{Com}(m; r) \cdot \mathrm{Com}(m'; r') = \mathrm{Com}(m + m'; r + r')$. Kısım 9.6 ve 9.7 bu tür çarpımlar kullanır.

::: example ex:zkpf-pedersen (2039 modülünde bir Pedersen taahhüdü)
Örnek grubu alın: $g = 4$ ile, $P = 2039$ modülündeki karelerin $q = 1019$ asal mertebeli grubu. $h = 9$ olsun. Bütün üsler üzerinde bir arama $\log_4 9 = 515$ verir, ama kurulumun bu sayıyı unuttuğunu varsayalım. $m = 5$ için $r = 77$ ile taahhütte bulunmak üzere Peggy şunu gönderir:
$$ c = 4^5 \cdot 9^{77} \equiv 1024 \cdot 1780 \equiv 1893 \pmod{2039} . $$
Sonra $(5, 77)$ gönderir ve Victor aynı çarpımı hesaplar. Başka her mesaj için, ispattaki birebir örten dönüşüm gereğince, 1893'ü açan tek bir $r'$ vardır. Gizli 515 ile yukarıdaki formül onu bulur: $r' = 540$ kutuyu $m' = 6$'ya, $r' = 1003$ ise $m' = 7$'ye açar. İki açılış da doğrulamadan geçer; bunu bir program teyit eder.
:::

## Bir üreteçten taahhüt

Bir taahhüt daha zayıf bir varsayıma da dayanabilir. $n$ bitten $3n$ bite bir [[pseudorandom-generator|sözde rastgele üreteç]], verimli ve deterministik bir $G : \{0, 1\}^n \to \{0, 1\}^{3n}$ dönüşümüdür. Düzgün dağılımlı bir $s$ tohumu için $G(s)$'yi $3n$ bitlik düzgün dağılımlı bir kelimeden ayırt etmede her verimli ayırt edicinin (@def:secd-distinguisher) avantajı ihmal edilebilirse üreteç güvenlidir (@def:owfn-prg). Naor'un şeması [@naor1991] tek bir bit için taahhütte bulunur. $\mathrm{Setup}$ algoritması düzgün dağılımlı bir $\rho \in \{0, 1\}^{3n}$ çeker ve taahhütler şunlardır:
$$ \mathrm{Com}_\rho(0; s) = G(s) , \qquad \mathrm{Com}_\rho(1; s) = G(s) \oplus \rho , \qquad s \in \{0, 1\}^n . $$

::: proposition prop:zkpf-naor (Naor'un taahhüdü)
Naor'un taahhüdü istatistiksel olarak bağlayıcıdır: bir taahhüdün iki bite de açılışının bulunmasının $\rho$ üzerinden olasılığı en çok $2^{-n}$'dir. $G$ güvenli bir sözde rastgele üreteçse taahhüt hesaplamalı olarak gizleyicidir.
:::

İki bite de açılış, $G(s) = G(s') \oplus \rho$, yani $\rho = G(s) \oplus G(s')$ demektir. $\rho$'nun $2^{3n}$ değeri arasında böyle en çok $2^{2n}$ kelime vardır. Gizleyicilik için, $U$ düzgün dağıldığında $U \oplus \rho$ da düzgün dağıldığından iki taahhüt de düzgün dağılımlı bir kelime gibi görünür. $G$'ye indirgemeyi içeren tam ispat @exr:zkpf-naor alıştırmasıdır.

## Bir taraf bedava

Pedersen'in şeması yalnızca verimli saldırganlar için bağlayıcıdır, Naor'unki yalnızca verimli olanlardan gizler. Bu bir rastlantı değildir.

::: proposition prop:zkpf-not-both (Hiçbir taahhüt hem mükemmel gizleyici hem mükemmel bağlayıcı değildir)
Bir taahhüt şemasının her $pk$ için en az iki mesajı olsun. Şema mükemmel gizleyiciyse her $pk$ için her taahhüdün her mesaja açılışı vardır, bu yüzden süresi sınırsız bir saldırgan bağlayıcılık oyununu 1 olasılıkla kazanır. Şema mükemmel bağlayıcıysa süresi sınırsız bir saldırgan gizleyicilik oyununu 1 olasılıkla kazanır.
:::

İspat @exr:zkpf-not-both alıştırmasıdır. Demek ki her şema, hangi tarafın bir varsayıma dayanacağını seçer. Mükemmel gizleyici bir taahhüt üzerine kurulan bir ispat mükemmel sıfır bilgili olabilir, ama yalnızca verimli ispatlayıcılara karşı sağlamdır; böyle bir ispata argüman denir. Mükemmel bağlayıcı bir taahhüt üzerine kurulan bir ispat her ispatlayıcıya karşı sağlamdır, ama yalnızca hesaplamalı sıfır bilgilidir. Sonraki kısmın ispatı, @exr:zkpf-elgamal-commitment alıştırmasındaki $(g^r, g^m h^r)$ taahhüdüyle ikinci yolu tutar.

::: check chk:zkpf-commitments
1. @ex:zkpf-pedersen içinde 1893'ü $m' = 5$'e hangi $r'$ açar ve neden yalnızca bir tane vardır?
2. Bir kurulum Pedersen'in şemasında $h = 1$ döndürüyor. Hangi özellik nasıl bozulur?
3. Naor'un şeması neden $3n$ çıktı biti kullanır? $2n$ bitle bağlayıcılık ispatındaki sayımda ne ters gider?
:::
