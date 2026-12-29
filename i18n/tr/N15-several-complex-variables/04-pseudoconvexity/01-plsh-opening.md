---
title: "Sınırda bir test"
source: content/N15-several-complex-variables/04-pseudoconvexity/01-plsh-opening.md
source_hash: "c52f05e0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$B_2$ yuvarı Bölüm 3'ün her testinden geçer. Dışbükeydir, dolayısıyla @prop:dhol-operations önermesinin 1. maddesi gereğince bir holomorfluk bölgesidir. Şimdi şu kabuğu alın:
$$ S = \{ (z, w) \in \mathbb{C}^2 : \tfrac12 < \lvert (z, w) \rvert < 1 \} . $$ {#eq:plsh-shell}
@thm:hart-extension gereğince her $f \in \mathcal{O}(S)$, $B_2$'ye genişler, dolayısıyla $S$ bir holomorfluk bölgesi değildir. Bunun nedeni dış küre değildir, çünkü yuvarda da o vardır. Neden iç kürededir.

Yerel olarak iki küre aynı yüzeydir. Bir homoteti birini öteki üzerine götürür. Tek fark yandır: dış kürenin yakınında kabuk içeride, iç kürenin yakınında, @fig:plsh-two-sides içindeki gibi, dışarıdadır. Demek ki yüzeyin bir yanı iyi, öteki yanı kötüdür ve bunu bir noktanın yakınında görebiliriz.

## Küreye değen bir doğru

$p = (\frac12, 0)$, iç kürenin bir noktası olsun. $\{ (\frac12, \tau) : \tau \in \mathbb{C} \}$ karmaşık doğrusu $p$'den geçer ve şu geçerlidir:
$$ \bigl\lvert (\tfrac12, \tau) \bigr\rvert^2 = \tfrac14 + \lvert \tau \rvert^2 . $$ {#eq:plsh-line}
Demek ki doğru, yarıçapı $\frac12$ olan kapalı yuvarla yalnızca $p$ noktasında kesişir. Şimdi doğruyu biraz hareket ettirin. $\frac12 \le x \le \frac35$ için, $\lvert \zeta \rvert \le 1$ ile $\varphi_x(\zeta) = (x, \frac12 \zeta)$ olsun. Her $\varphi_x$, $\mathbb{C}^2$'de bir disktir. Bu disklerin sınır çemberleri, $\frac12 \le x \le \frac35$ ve $\lvert w \rvert = \frac12$ olan bütün $(x, w)$'lerin $K$ kompakt kümesini oluşturur. Noktalarının normları $\sqrt{0.5} \approx 0.707$ ile $\sqrt{0.61} \approx 0.781$ arasındadır, dolayısıyla $K \subset S$'dir. $x > \frac12$ için diskin tamamı $S$'nin içindedir. Bu disk üzerindeki maksimum ilkesi her $f \in \mathcal{O}(S)$ için $\lvert f(x, 0) \rvert \le \max_K \lvert f \rvert$ verir. Demek ki $\frac12 < x \le \frac35$ olan $(x, 0)$ noktaları $\hat K_S$ örtüsüne aittir. $x \to \frac12$ iken $p \notin S$'ye yaklaşırlar, dolayısıyla örtü kompakt değildir.

Bu ispat $S$'nin yalnızca $p$ yakınındaki küçük bir parçasını kullanır. İşler, çünkü $\varphi_x$ diskinin sınırı içeride kalırken önce merkezi bölgenin dışına düşer. Dış kürede aynı doğru zarar vermez: $(1, 0)$ yakınında, bir nokta dışında, yuvarın dışındadır.

## Hangi sayı karar verir?

Başka biçimde eğrilmiş bir yüzeye bakalım. $\alpha \in \mathbb{C}$ ve $c \in \mathbb{R}$ olsun ve
$$ \Omega = \{ (z, w) : \operatorname{Re} w + \operatorname{Re}(\alpha z^2) + c \lvert z \rvert^2 < 0 \} $$ {#eq:plsh-model}
bölgesini 0 sınır noktasının yakınında ele alın. $w = 0$ doğrusu sınıra orada değer. Doğru üzerinde sol taraf $\operatorname{Re}(\alpha z^2) + c \lvert z \rvert^2$'dir ve $\lvert \alpha \rvert > \lvert c \rvert$ için bu fonksiyon 0 yakınında iki işareti de alır. Demek ki doğrunun bir kısmı içeride, bir kısmı dışarıdadır. Ama $\alpha$'lı terim gerçek bir fark değildir. $(z, w) \mapsto (z, w + \alpha z^2)$ dönüşümü biholomorftur ve bu terimi yok eder. $c$ sayısı bu yolla yok edilemez ve kararı onun işareti verecektir.

$c$ için, $\alpha$'yı görmeyen bir formül vardır. $\operatorname{Re}(\alpha z^2)$'nin 0 çevresindeki bir çember üzerindeki ortalaması 0'dır. Demek ki $c$, sol tarafın $\lvert z \rvert = r$, $w = 0$ çemberi üzerindeki ortalamasının $r^2$'ye bölünmüşüdür.

Dışbükeylik, bir doğru parçasının ortasındaki değeri uçlarındaki değerlerle karşılaştırır. Karmaşık teoride bir diskin merkezindeki değeri sınır çemberi üzerindeki ortalamayla karşılaştırırız; önce düzlemde, sonra $\mathbb{C}^n$'deki her karmaşık doğru üzerinde.

::: check chk:plsh-opening
1. Tek değişkendeki kabuğun, $\{ \frac12 < \lvert z \rvert < 1 \} \subset \mathbb{C}$'nin, neden $S$'nin kusuru yoktur? Akıl yürütmenin hangi parçası eksiktir?
2. @eq:plsh-model içinde $c = -1$ alın. $\Omega$'da, merkezleri 0'a yaklaşan, sınır çemberleri ise $\Omega$'nın kompakt bir altkümesinde kalan diskler bulun.
:::
