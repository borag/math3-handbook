---
title: "Park ve Pham teoremi"
source: content/D4-probabilistic-method/12-thresholds/04-kkc-park-pham.md
source_hash: "915b6b8c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım Kahn ve Kalai sanısını açık sabitlerle ispatlar. İspat Park ve Pham'ı izler [@parkpham2024], ama onların büyüklüğü sabit olan kümelerinin yerine bağımsız turlar ve yarıya bölme koyar. Birkaç turda rastgele bir $W$ kümesi kurar ve $W$'nin en az $1/2$ olasılıkla $\mathcal{F}$ içinde olduğunu gösterir. $W$, $\mathcal{F}$ içinde değilse ispat $W$'den $\mathcal{F}$'nin bir örtüsünü kurar ve bir sayma lemması bu örtünün ortalamada ucuz olduğunu gösterir. $\mathcal{F}$'nin $q(\mathcal{F})$'nin üstünde ucuz bir örtüsü olmadığından başarısızlık seyrek olmak zorundadır.

::: theorem thm:kkc-park-pham (Park-Pham teoremi) {lean="none: the Park-Pham theorem is a long proof"}
$\mathcal{F}$, sonlu bir kümenin alt kümelerinden oluşan, aşikâr olmayan bir yukarı küme ve $q = q(\mathcal{F})$, $\ell = \ell(\mathcal{F})$ olsun. O zaman
$$ p_c(\mathcal{F}) \le 16 \, q \, \big( \lfloor \log_2 \ell \rfloor + 1 \big) . $$ {#eq:kkc-park-pham}
olur. $\ell \ge 2$ ise $p_c(\mathcal{F}) \le 32 \, q \log_2 \ell < 46.2 \, q \ln \ell$'dir.
:::

Bu sonuca **Park-Pham teoremi** (Park-Pham theorem) deriz. İkinci biçim birinciden çıkar: $\ell \ge 2$ için $\lfloor \log_2 \ell \rfloor \ge 1$'dir, dolayısıyla $\lfloor \log_2 \ell \rfloor + 1 \le 2 \log_2 \ell$ ve $32 / \ln 2 < 46.2$ olur. $K = 46.2$ sabiti en iyisi değildir. Önemli olan, bir sabitin var olması ve $\mathcal{F}$'ye bağlı olmamasıdır. @thm:kkc-q-le-pc ile birlikte teorem, $p_c$'yi, sabit çarpanlar farkıyla, $q$ ile $q \log \ell$ arasına yerleştirir.

## Parçalar

İspat boyunca $X$'in alt kümelerinin bir sırasını sabitleyin; böylece bir ailenin “ilk üyesi” sözünün bir anlamı olur.

$\mathcal{H}'$, $X$'in alt kümelerinden oluşan bir aile, $S \in \mathcal{H}'$ ve $W \subseteq X$ olsun. $\mathcal{H}'$'nün $S'' \subseteq W \cup S$ olan $S''$ üyeleri arasından, $|S'' \setminus W|$ değeri en küçük olanların ilkini alın. $S$'nin *minimal parçası* şudur:
$$ T(S, W) = S'' \setminus W . $$ {#eq:kkc-fragment}
Böyle bir $S''$ vardır, çünkü $S$'nin kendisi $W \cup S$'nin içindedir. Dolayısıyla $|T(S, W)| \le |S \setminus W|$'dir. @fig:kkc-fragment bir örnek gösteriyor. Parçanın, tanımından hemen çıkan üç özelliği vardır:

1. $T(S, W) \subseteq S$, çünkü $S'' \subseteq W \cup S$'dir;
2. $T(S, W) \cap W = \emptyset$;
3. $T(S, W) \cup W$, $\mathcal{H}'$'nün $S''$ üyesini içerir.

::: figure fig:kkc-fragment {fig=d4-kkc-fragment width=1}
Bir minimal parça. Ailenin dört üyesi vardır. Bunlardan $S$ ve $S''$, $W \cup S$'nin içindedir; $W$'nin dışında $3$ noktası olan ve çizilmemiş üçüncü bir üye de öyledir. $S$ üyesinin $W$'nin dışında $4$, $S''$'nün $2$ noktası vardır; dolayısıyla $S''$ kazanır ve $T(S, W) = S'' \setminus W$ parçası, daha büyük çizilmiş iki noktadan oluşur. Parça $S$'nin içindedir ve $W$ ile kesişmez.
:::

Parça, $W$ verildikten sonra $S$'nin, ailenin izin verdiği en ucuz biçimde, hâlâ gereken kısmıdır. $W$ çok noktalı rastgele bir kümeyse parçaların çoğu küçüktür. Bir sonraki lemma bunu kesinleştirir.

::: lemma lem:kkc-fragment (Büyük parçalar seyrektir) {lean="none: rests on the fragment construction of the Park-Pham proof"}
$\mathcal{H}'$, $X$'in, her birinin en çok $m$ noktası olan alt kümelerinden oluşan bir aile olsun. $0 < \rho \le 1$ ve $W = X_\rho$ olsun. Bir $t \ge 0$ tam sayısı için $M_t$, $S \in \mathcal{H}'$ üzerinden, büyüklüğü $t$ olan birbirinden farklı $T(S, W)$ kümelerinin sayısı olsun. O zaman
$$ \mathbb{E}[M_t] \le \binom{m}{t} \Big( \frac{1 - \rho}{\rho} \Big)^t . $$
:::

::: proof
$A$, bir $S \in \mathcal{H}'$ için $T = T(S, W)$ olan ve $|T| = t$ olan $(W, T)$ ikililerinin kümesi olsun. O zaman
$$ \mathbb{E}[M_t] = \sum_{(W, T) \in A} \mathbb{P}(X_\rho = W) . $$
Her $(W, T) \in A$ ikilisini, $Z = W \cup T$ olmak üzere $(Z, T)$ ikilisine götürün.

$\mathcal{H}'$'nün $U \subseteq Z$ olan her $U$ üyesinin $U \setminus W = T$ eşitliğini sağladığını öne sürüyoruz. Tanımdaki $S''$ üyesiyle $T = T(S, W)$ olsun. $T \subseteq S$ olduğundan $U \subseteq W \cup T \subseteq W \cup S$ elde ederiz, dolayısıyla $U$, tanımın karşılaştırdığı üyelerden biridir. Demek ki $|U \setminus W| \ge |S'' \setminus W| = |T|$'dir. Ama $U \subseteq W \cup T$ olması $U \setminus W \subseteq T$ de verir. İki kümenin büyüklüğü aynıdır, dolayısıyla $U \setminus W = T$'dir.

Özellik 3 gereğince $\mathcal{H}'$'nün bir üyesi $Z$'nin içindedir. $S^*(Z)$ bu türden üyelerin ilki olsun. Yukarıdaki iddia gereğince $T = S^*(Z) \setminus W$, dolayısıyla $T \subseteq S^*(Z)$ olur. $T \cap W = \emptyset$ olduğundan $W = Z \setminus T$'yi geri elde ederiz, dolayısıyla dönüşüm birebirdir. Görüntüsü, $S^*(Z)$'nin var olduğu, $T \subseteq S^*(Z)$ ve $|T| = t$ olan $(Z, T)$ ikililerinin kümesinin içindedir. $|S^*(Z)| \le m$ olduğundan her $Z$ için en çok $\binom{m}{t}$ tane böyle $T$ kümesi vardır.

Son olarak $|W| = |Z| - t$'dir, dolayısıyla
$$ \mathbb{P}(X_\rho = W) = \rho^{|Z| - t} (1 - \rho)^{N - |Z| + t} = \mathbb{P}(X_\rho = Z) \Big( \frac{1 - \rho}{\rho} \Big)^t . $$
Dönüşümün görüntüsü üzerinden toplayınca
$$ \mathbb{E}[M_t] \le \sum_{Z \subseteq X} \binom{m}{t} \Big( \frac{1 - \rho}{\rho} \Big)^t \mathbb{P}(X_\rho = Z) = \binom{m}{t} \Big( \frac{1 - \rho}{\rho} \Big)^t . $$
:::

Lemma, ailenin kümelerini değil, parçaları sayar. Sınır $|\mathcal{H}'|$'ye bağlı değildir ve $\mathcal{F}$'nin büyüklüğünün teoreme girmemesinin nedeni budur.

Bir program parçayı, aile üzerinde bir geçişle bulur. Her kümeyi bir bit kelimesi olarak saklar; böylece $U \subseteq W \cup S$, `u &^ (w | s) == 0` testi olur.

::: algorithm alg:kkc-fragment (Minimal parça)
1. $best$'i “yok” yapın
2. $\mathcal{H}'$'nün her $u$ üyesi için, sabitlenen sırada: $u \subseteq W \cup S$ ise ve ayrıca ya $best$ “yok” ya da $|u \setminus W| < |best|$ ise $best = u \setminus W$ yapın
3. $best$'i döndürün
:::

```go file=examples/D4/thresholds/thresholds.go region=fragment
best, found := uint32(0), false
for _, u := range h {
    if u&^(w|s) == 0 { // u lies inside W and S together
        if t := u &^ w; !found || size(t) < size(best) {
            best, found = t, true
        }
    }
}
```

Testler üç özelliği, her birinde rastgele bir $W$ kümesi olan $200$ rastgele aile üzerinde kontrol eder. @lem:kkc-fragment lemmasını da kesin olarak kontrol eder. En çok $8$ nokta üzerindeki $40$ rastgele aile için ve $\rho \in \{0.1, 0.3, 0.5, 0.8, 1\}$ için $\mathbb{E}[M_t]$'yi $2^N$ tane $W$ kümesinin hepsi üzerinden bir toplam olarak hesaplar ve sınırla karşılaştırır.

## Turlar

Şimdi $p > q(\mathcal{F})$ sabitleyin; böylece $\mathcal{F}$, $p$-küçük değildir: $p$'de her örtünün bedeli $1/2$'den büyüktür. Şöyle olsun:
$$ r = \lfloor \log_2 \ell \rfloor + 1 , \qquad \rho = 16 p . $$
$16 r p < 1$ olduğunu varsayabiliriz, çünkü öteki durumda $p_c(\mathcal{F}) < 1 \le 16 r p$ olur. O zaman $\rho < 1$'dir. $W_1, \dots, W_r$, her birinin dağılımı $X_\rho$'nun dağılımı olan bağımsız rastgele kümeler ve $W = W_1 \cup \dots \cup W_r$ olsun.

Turların sınırları $\ell_0 = \ell$ ve $\ell_i = \lfloor \ell_{i-1}/2 \rfloor$'dir, dolayısıyla $\ell_i = \lfloor \ell / 2^i \rfloor$'dir. $2^{r-1} \le \ell < 2^r$ olduğundan $\ell_{r-1} \ge 1$ ve $\ell_r = 0$ elde ederiz. $\mathcal{F}$'nin minimal elemanları olan $\mathcal{H}_0 = \mathcal{H}$ ile başlayın. $i = 1, \dots, r$ turunda her $S \in \mathcal{H}_{i-1}$ için $T_i(S)$, $\mathcal{H}' = \mathcal{H}_{i-1}$ ailesine göre $T(S, W_i)$ minimal parçası olsun. Parçaları büyüklüklerine göre ayırın:
$$ \mathcal{H}_i = \{ T_i(S) : S \in \mathcal{H}_{i-1}, \ |T_i(S)| \le \ell_i \} , \qquad \mathcal{G}_i = \{ T_i(S) : S \in \mathcal{H}_{i-1}, \ |T_i(S)| > \ell_i \} . $$
Küçük parçalar bir sonraki tura geçer, büyük parçalar bir kenara ayrılır. Tümevarımla, $\mathcal{H}_i$'nin her üyesinin en çok $\ell_i$ noktası vardır. @fig:kkc-rounds turların rastgele kümelerini gösteriyor.

::: figure fig:kkc-rounds {fig=d4-kkc-rounds width=1}
$\ell = 8$, dolayısıyla $r = 4$ için, $24$ noktalı bir küme üzerinde ispatın turları. Her $W_i$ turu her noktayı, birbirinden bağımsız olarak, $\rho = 0.2$ olasılıkla içerir (tohum 2026) ve $\ell_i$ sınırı sağdadır: $4$, $2$, $1$ ve $0$. Turlar $3$, $3$, $4$ ve $1$ nokta, en alt satırdaki $W$ birleşimleri ise $10$ nokta içerir. Birleşimin dağılımı, $p' = 1 - 0.8^4 = 0.5904$ ile $X_{p'}$'nün dağılımıdır.
:::

Özellik 3 ve $i$ üzerinde tümevarım gereğince, $\mathcal{H}_i$'nin her üyesinin $W_1 \cup \dots \cup W_i$ ile birleşimi $\mathcal{H}$'nin bir üyesini içerir. $i = 0$ için bu açıktır. $T = T_i(S) \in \mathcal{H}_i$ ise $T \cup W_i$, $\mathcal{H}_{i-1}$'in bir $S''$ üyesini, $S'' \cup W_1 \cup \dots \cup W_{i-1}$ de $\mathcal{H}$'nin bir üyesini içerir.

::: lemma lem:kkc-cover (Büyük parçalar bir örtü oluşturur) {lean="none: rests on the fragment construction of the Park-Pham proof"}
$W \notin \mathcal{F}$ ise $\mathcal{G} = \mathcal{G}_1 \cup \dots \cup \mathcal{G}_r$, $\mathcal{F}$'nin bir örtüsüdür.
:::

::: proof
$\ell_r = 0$ olduğundan $\mathcal{H}_r$ ailesi ya boştur ya da $\{ \emptyset \}$'ye eşittir. $\emptyset \in \mathcal{H}_r$ ise lemmadan önceki açıklama gereğince $W = \emptyset \cup W_1 \cup \dots \cup W_r$, $\mathcal{H}$'nin bir üyesini içerir, dolayısıyla $W \in \mathcal{F}$ olur. Demek ki $W \notin \mathcal{F}$ olması $\mathcal{H}_r = \emptyset$ verir.

$S_0 \in \mathcal{H}$ olsun. Parçalarını izleyin: $T_i(S_{i-1})$ küçük olduğu sürece $S_i = T_i(S_{i-1}) \in \mathcal{H}_i$ olsun. $\mathcal{H}_r$ boş olduğundan zincir, $T_i(S_{i-1}) \in \mathcal{G}_i$ olan bir $i \le r$ turunda durur. Özellik 1 gereğince $T_i(S_{i-1}) \subseteq S_{i-1} \subseteq \dots \subseteq S_0$ olur. Demek ki $S_0$, $\mathcal{G}$'nin bir üyesini içerir.
:::

Testler turları $500$ rastgele aile üzerinde, her noktayı $0.3$ olasılıkla içeren rastgele $W_i$ kümeleriyle çalıştırır. Her çalıştırmada $\mathcal{H}_r$'nin boş olmayan hiçbir küme içermediğini kontrol eder. $W \notin \mathcal{F}$ olan her çalıştırmada $\mathcal{H}_r$'nin boş, $\mathcal{G}$'nin de bir örtü olduğunu kontrol eder.

## Teoremin ispatı

::: proof
@thm:kkc-park-pham teoreminin ispatı. $p$, $r$, $\rho$ ve turlar yukarıdaki gibi kalsın. $C$, $\mathcal{G}$'nin $p$'deki bedeli olsun. $\mathcal{F}$, $p$-küçük olmadığından, @lem:kkc-cover ve Markov eşitsizliği gereğince
$$ \mathbb{P}(W \notin \mathcal{F}) \le \mathbb{P}(C > 1/2) \le 2 \, \mathbb{E}[C] , $$
olur. $\mathbb{E}[C]$'yi sınırlayalım.

$\mathcal{G}$'nin bedeli en çok $\mathcal{G}_1, \dots, \mathcal{G}_r$'nin bedellerinin toplamıdır. Bir $i$ turu sabitleyin ve $m = \ell_{i-1}$ olsun. $\mathcal{H}_{i-1}$ ailesi yalnızca $W_1, \dots, W_{i-1}$'e bağlıdır ve $W_i$ bunlardan bağımsızdır. Dolayısıyla $W_1, \dots, W_{i-1}$ verildiğinde @lem:kkc-fragment lemmasını $\mathcal{H}' = \mathcal{H}_{i-1}$'e uygulayabiliriz. Büyük bir parçanın büyüklüğü $t > \ell_i = \lfloor m/2 \rfloor$, yani $t \ge (m + 1)/2$'dir. $(1 - \rho) p / \rho \le p / \rho = 1/16$ olduğundan
$$ \mathbb{E}[\text{bedel: } \mathcal{G}_i] \le \sum_{t \ge (m + 1)/2} \binom{m}{t} \Big( \frac{1 - \rho}{\rho} \Big)^t p^t \le \sum_{t \ge (m + 1)/2} \binom{m}{t} 16^{-t} \le 4^{-(m + 1)} \sum_{t = 0}^{m} \binom{m}{t} = \frac{2^{-m}}{4} . $$
$\ell_0 > \ell_1 > \dots > \ell_{r-1} \ge 1$ sınırları birbirinden farklı pozitif tam sayılardır. Dolayısıyla
$$ \mathbb{E}[C] \le \frac{1}{4} \sum_{i=1}^{r} 2^{-\ell_{i-1}} < \frac{1}{4} \sum_{m=1}^{\infty} 2^{-m} = \frac{1}{4} , $$
ve $\mathbb{P}(W \notin \mathcal{F}) < 1/2$ olur.

Her nokta, birbirinden bağımsız olarak, $(1 - \rho)^r$ olasılıkla $W$'nin dışındadır; dolayısıyla $W$'nin dağılımı, $p' = 1 - (1 - \rho)^r$ ile $X_{p'}$'nün dağılımıdır. Turlar üzerinden birleşim sınırı gereğince $p' \le r \rho = 16 r p$'dir. Demek ki $\mu_{p'}(\mathcal{F}) > 1/2$'dir ve $\mu_p(\mathcal{F})$ arttığından $p_c(\mathcal{F}) < p' \le 16 r p$ olur. Bu, her $p > q(\mathcal{F})$ için geçerlidir. $p$'yi azaltarak $q(\mathcal{F})$'ye götürmek @eq:kkc-park-pham eşitsizliğini verir.
:::

$\lfloor \log_2 \ell \rfloor + 1$ çarpanı, $\ell$'yi yarıya bölerek $0$'a indiren turları sayar; $16$ çarpanı da her büyük parçayı, turunun rastgele kümesine kıyasla ucuz yapar.

Testler, en çok $8$ nokta üzerindeki $50$ rastgele aile için, @sec:kkc-expectation kısmındaki gibi $q$ ve $p_c$'yi hesaplar ve @eq:kkc-park-pham eşitsizliğini kontrol eder. Karşılaştıkları en büyük $p_c / \big( q (\lfloor \log_2 \ell \rfloor + 1) \big)$ oranı $1.27$'dir; bu, $16$'nın çok altındadır.

## Kesirli biçim

Frankston, Kahn, Narayanan ve Park teoremi hemen çıkar.

::: corollary cor:kkc-fknp (Kesirli beklenen değer eşikleri) {lean="none: rests on thm:kkc-park-pham"}
Aşikâr olmayan her $\mathcal{F}$ yukarı kümesi için $p_c(\mathcal{F}) \le 16 \, q_f(\mathcal{F}) \big( \lfloor \log_2 \ell \rfloor + 1 \big)$ olur. $\mathcal{F}$'nin minimal elemanları $\tau$-yayılmış bir ölçü taşıyorsa $p_c(\mathcal{F}) \le 16 \, \tau \big( \lfloor \log_2 \ell \rfloor + 1 \big)$ olur.
:::

::: proof
@prop:kkc-fractional gereğince $q(\mathcal{F}) \le q_f(\mathcal{F})$, @prop:kkc-spread-bound gereğince $q(\mathcal{F}) < \tau$'dur. İki sınırdan her birini @eq:kkc-park-pham eşitsizliğine koyun.
:::

Uygulamada kullanılan, ikinci biçimdir. @sec:kkc-consequences, rastgele çizgelerin ve hiperçizgelerin üç özelliği için yayılmış bir ölçü bulur.

::: check chk:kkc-park-pham
1. $\ell = 1$ için ispat kaç tur kullanır ve $\ell_0$ ile $\ell_1$ nedir?
2. @lem:kkc-fragment lemmasının ispatında $(W, T) \mapsto (W \cup T, T)$ dönüşümü neden birebirdir?
3. İspat $p > q(\mathcal{F})$ olduğunu nerede kullanır?
:::
