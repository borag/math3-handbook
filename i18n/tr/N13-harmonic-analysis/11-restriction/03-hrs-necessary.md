---
title: "Neler geçerli olmalıdır"
source: content/N13-harmonic-analysis/11-restriction/03-hrs-necessary.md
source_hash: "22aca5a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sabit bir fonksiyon

Genişletme operatörünü basit fonksiyonlarla test ederiz. Birincisi $g = 1$'dir.

::: example ex:hrs-constant (Küre üzerinde $1$ sabiti)
$\mathbb{R}^3$'teki birim küre için @eq:hos-sphere-three şunu verir:
$$ E1(x) = \hat\sigma(x) = \frac{2 \sin(2\pi |x|)}{|x|} . $$ {#eq:hrs-constant}
Kutupsal koordinatlarda $\int |E1|^q \, dx$, $\int_0^\infty r^{2-q} |{\sin(2\pi r)}|^q \, dr$'nin bir sabit katıdır. Bu, ancak ve ancak $q > 3$ ise sonludur. Demek ki $E$, $L^\infty(\sigma)$'yı $L^3(\mathbb{R}^3)$'ün içine götürmez.
:::

$\mathbb{R}^n$'de @eq:hos-sphere asimptotik formülü, aynı biçimde, ancak ve ancak $q > \frac{2n}{n-1}$ ise $E1 \in L^q$ olduğunu verir (@exr:hrs-constant). @eq:hrs-dual-bounds gereğince küreye kısıtlama için bir sınır $E1 \in L^{p'}$'yü gerektirir. Bu, küre üzerindeki her $q$ üssü için, $p' > \frac{2n}{n-1}$, yani $p < \frac{2n}{n+1}$ koşuludur.

## Küçük bir takke

İkinci test küçük bir takkenin gösterge fonksiyonudur. $\delta > 0$ için $S_\delta$, birim kürenin bir $\xi_0$ noktasına uzaklığı en çok $\delta$ olan parçası olsun. Çapı yaklaşık $2\delta$'dır, ama $\xi_0$ yönündeki kalınlığı yalnızca $\frac{\delta^2}{2}$'dir. $\xi \in S_\delta$ olan $e^{2\pi i x \cdot \xi}$ dalgaları, $x$ dual tüpte olduğu sürece, hemen hemen aynı fazdadır (@fig:hrs-knapp). Sabitler farkıyla bu tüpün $\xi_0$ yönündeki uzunluğu $\delta^{-2}$, genişliği $\delta^{-1}$'dir.

::: figure fig:hrs-knapp {fig=n13-hrs-knapp width=0.95}
$\delta = \frac12$ için, birim çember üzerinde yarıçapı $\delta$ olan bir takke (solda) ve dual tüpü (sağda). Takkenin kalınlığı $\frac{\delta^2}{2} = \frac18$'dir. Tüpün kenarlarının oranı $\delta^{-1} = 2$'nin $\delta^{-2} = 4$'e oranıdır. Takkenin dar kenarı, tüpün uzun kenarının yönündedir.
:::

$x' \perp \xi_0$ ile $x = x' + t \xi_0$ yazalım ve $|x'| \le \frac{1}{12\delta}$ ve $|t| \le \frac{1}{6\delta^2}$ olduğunu varsayalım. O zaman $\xi \in S_\delta$ için $|x \cdot (\xi - \xi_0)| \le |x'| \, \delta + |t| \, \frac{\delta^2}{2} \le \frac16$'dır. Demek ki $e^{2\pi i x \cdot (\xi - \xi_0)}$'ın gerçek kısmı en az $\frac12$'dir ve
$$ |E 1_{S_\delta}(x)| = \Big| \int_{S_\delta} e^{2\pi i x \cdot (\xi - \xi_0)} \, d\sigma(\xi) \Big| \ge \tfrac12 \, \sigma(S_\delta) \ge c \, \delta^{n-1} . $$ {#eq:hrs-knapp}
Tüpün hacmi $c \, \delta^{-(n-1)} \, \delta^{-2} = c \, \delta^{-(n+1)}$'dir. Bir $s < \infty$ için $\lVert Eg \rVert_{s} \le C \lVert g \rVert_{L^2(\sigma)}$ olduğunu varsayalım. $g = 1_{S_\delta}$ için bu, $\delta^{n-1} \, \delta^{-(n+1)/s} \le C \delta^{(n-1)/2}$ verir. $\delta \to 0$ yaparız ve $\frac{n+1}{s} \le \frac{n-1}{2}$ elde ederiz. Bu, **Knapp örneği**dir (Knapp example). Aynı test, her yüzey ve onun üzerindeki her üs için, kısıtlama operatöründe de işe yarar.

::: proposition prop:hrs-knapp (Knapp koşulu) {lean="none: Mathlib has no restriction estimates"}
$S$, $n \ge 2$ olmak üzere $\mathbb{R}^n$'de pürüzsüz bir hiperyüzey olsun ve $S$ üzerinde kompakt destekli olan ve özdeş olarak $0$ olmayan sürekli bir $\psi \ge 0$ fonksiyonuyla $\mu = \psi\sigma$ olsun. @eq:hrs-restriction, $1 < p \le \infty$ ve $1 \le q < \infty$ ile geçerliyse
$$ \frac{n+1}{p'} \le \frac{n-1}{q} . $$ {#eq:hrs-knapp-condition}
$q = 2$ için bu, $p' \ge \frac{2(n+1)}{n-1}$, başka bir deyişle $p \le \frac{2(n+1)}{n+3}$'tür.
:::

İspat @exr:hrs-knapp içindedir. Dönüşümü takkenin çevresindeki bir kutuda $1$ olan bir $f$ fonksiyonunu alır. Test yalnızca $S$'nin teğet düzlemine yakın olduğunu kullanır. $S$ düzse takke daha incedir ve koşul daha güçlüdür. Limitte hiperdüzlemi elde ederiz.

İki koşulu $(\frac1p, \frac1q)$ noktalarının karesinde çizeriz, bkz. @fig:hrs-diagram. Küre için, her iki koşulu da sağlayan noktaların bölgesinin dışında hiçbir sınır geçerli olamaz. Sonraki kısmın teoremi, Knapp doğrusu üzerinde $\frac1q = \frac12$ olan noktayı verir.

::: figure fig:hrs-diagram {fig=n13-hrs-diagram width=0.95}
Birim küre için $(\frac1p, \frac1q)$ noktaları, $n = 2$ (solda) ve $n = 3$ (sağda). Eğik doğru @eq:hrs-knapp-condition içindeki eşitliktir ve kesikli düşey doğru $\frac1p = \frac{n+1}{2n}$'dir. Koyu bölge bu bölümde ispatlanır. $n = 3$ için açık renkli şeride iki koşul da izin verir, ama bu şerit burada ispatlanmaz. Nokta, @thm:hrs-stein-tomas teoreminin üssüdür.
:::

$p = 1$ ve $q = \infty$ için sınır aşikârdır. Demek ki Riesz-Thorin teoremi, $(1, 0)$ ile çizilen nokta arasındaki doğru parçasının noktalarını verir. Bir sınır $(\frac1p, \frac1q)$'da geçerliyse aynı $p$ ve bütün daha küçük $q$'lar için de geçerlidir, çünkü $\mu$ sonludur. Bu, doğru parçasının yukarısındaki bütün noktaları verir.

::: check chk:hrs-necessary
1. Hangi $n$'ler için @fig:hrs-diagram içindeki nokta kesikli doğrunun üzerindedir?
2. $\mathbb{R}^2$'deki eğri, $0$'ın yakınında $\xi_2 = \xi_1^4$ olsun. $|\xi_1| \le \delta$ parçasının dual tüpünün büyüklüğü nedir ve $q = 2$ için $p' \ge 6$'nın yerini hangi koşul alır?
3. @eq:hrs-knapp içinde $|E1_{S_\delta}|$'nın büyük olduğu küme $0$'ın çevresinde bir tüptür. Onu başka bir $x_0$ merkezine nasıl taşırız?
:::
