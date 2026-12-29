---
title: "Bütün sınırdan genişletme"
source: content/N15-several-complex-variables/11-bergman-kernel/07-berg-bochner.md
source_hash: "a72fd00a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{C}$'deki birim çember üzerinde $\bar z$ fonksiyonu $\frac1z$'ye eşittir. $\oint \bar z \, dz = 2 \pi i \ne 0$ olduğundan bu, $\Delta$ üzerinde holomorf olan bir fonksiyonun sınır değeri değildir. $n \ge 2$ olmak üzere $\mathbb{C}^n$'de teğetsel denklemler böyle bir sınır değeri için gerekli bir koşuldur ve bu kısımda bunların yeterli de olduğunu gösteriyoruz. İspat, bir genişlemenin hatasını $\partial\Omega$'da öyle küçültür ki hatayı 0 ile devam ettirebiliriz.

::: lemma lem:berg-flat (Neredeyse holomorf olan bir genişleme) {lean="none: not in Mathlib"}
$\rho$, açık bir $V \subseteq \mathbb{C}^n$ kümesi üzerinde, $M = \{ z \in V : \rho(z) = 0 \}$ üzerinde $d\rho \ne 0$ olan gerçek bir $C^\infty$ fonksiyonu olsun. $M$ üzerinde $C^\infty$ sınıfından her $f$ CR fonksiyonunun, $M$'nin bir komşuluğuna, $C^\infty$ sınıfından ve şunu sağlayan bir $f_2$ genişlemesi vardır:
$$ \bar\partial f_2 = \rho^2 \beta , $$ {#eq:berg-flat}
burada $\beta$, katsayıları $C^\infty$ olan bir $(0, 1)$-formdur.
:::

::: proof
$M$ yakınında tanımlı ve $M$ üzerinde 0 olan bir $C^\infty$ fonksiyonu, $\rho$ çarpı bir $C^\infty$ fonksiyonudur. Bu, $\rho$'yu içeren yerel koordinatlarda Taylor formülünden çıkar. @prop:berg-cr gereğince $M$ üzerinde $\bar\partial f_1 = 0$ olan bir $f_1$ genişlemesi vardır. Demek ki pürüzsüz bir $\beta_1$ formuyla $\bar\partial f_1 = \rho \beta_1$'dir. O zaman şu geçerlidir:
$$ 0 = \bar\partial \bar\partial f_1 = \bar\partial\rho \wedge \beta_1 + \rho \, \bar\partial\beta_1 . $$
$M$ üzerinde bu, $\bar\partial\rho \wedge \beta_1 = 0$ der, dolayısıyla $\beta_1$ orada $\bar\partial\rho$'nun bir katıdır. @eq:berg-h içindeki gibi, $M$ yakınında, $M$ üzerinde $\beta_1 = h_2 \, \bar\partial\rho$ olan bir $h_2$ $C^\infty$ fonksiyonu vardır. O hâlde $\beta_1 - h_2 \, \bar\partial\rho = \rho \beta_2$'dir. $f_2 = f_1 - \frac12 h_2 \rho^2$ alın. O zaman şu geçerlidir:
$$ \bar\partial f_2 = \rho \beta_1 - h_2 \, \rho \, \bar\partial\rho - \tfrac12 \rho^2 \, \bar\partial h_2 = \rho^2 \bigl( \beta_2 - \tfrac12 \bar\partial h_2 \bigr) . $$
:::

::: theorem thm:berg-bochner (Sınırdan genişletme) {lean="none: not in Mathlib"}
$n \ge 2$ olsun ve $\Omega \subset \mathbb{C}^n$, sınırı $C^\infty$ sınıfından olan sınırlı bir açık küme olsun ve $\mathbb{C}^n \setminus \overline\Omega$ bağlantılı olsun. $f$, $\partial\Omega$ üzerinde $C^\infty$ sınıfından bir CR fonksiyonu olsun. O zaman $\overline\Omega$ üzerinde sürekli, $\Omega$ üzerinde holomorf ve $\partial\Omega$ üzerinde $f$'ye eşit olan tam olarak bir $F$ fonksiyonu vardır.
:::

::: proof
*Teklik.* Böyle iki fonksiyonun farkı $\partial\Omega$ üzerinde 0'dır, dolayısıyla @thm:hsev-maximum gereğince 0'dır.

*Kompakt destekli bir form.* $\partial\Omega$'nın bir komşuluğu üzerinde, her sınır noktasının yakınında tanımlayıcı fonksiyon olan, $C^\infty$ sınıfından tek bir $\rho$ fonksiyonu vardır: yerel tanımlayıcı fonksiyonları bir birimin ayrışımıyla toplayın. $f_2$'yi @lem:berg-flat lemmasından alın ve $\partial\Omega$ yakınında 1 olan bir kesme fonksiyonuyla çarpın. Bu, $\partial\Omega$ üzerinde $g = f$ ve $\partial\Omega$ yakınında $\bar\partial g = \rho^2 \beta$ olan bir $g \in C_c^\infty(\mathbb{C}^n)$ verir. Şunu alın:
$$ \alpha = \bar\partial g \ \text{, şu küme üzerinde: } \Omega , \qquad \alpha = 0 \ \text{, şu küme üzerinde: } \mathbb{C}^n \setminus \Omega . $$
$\partial\Omega$ yakınında $\alpha = \min(\rho, 0)^2 \beta$'dır. $t \mapsto \min(t, 0)^2$ fonksiyonu $\mathbb{R}$ üzerinde $C^1$ sınıfındandır. Demek ki $\alpha$'nın katsayıları $C_c^1(\mathbb{C}^n)$'dedir. $\bar\partial\alpha = 0$ denklemi $\partial\Omega$'nın dışında geçerlidir, $\partial\Omega$'da da süreklilik gereğince geçerlidir.

*Düzeltme.* $k = 1$ ile @thm:hart-compact gereğince, $\bar\partial u = \alpha$ olan ve $\mathbb{C}^n \setminus \operatorname{supp} \alpha$'nın sınırsız bileşeni üzerinde $u = 0$ olan bir $u \in C_c^1(\mathbb{C}^n)$ vardır. $\mathbb{C}^n \setminus \overline\Omega$ kümesi bağlantılıdır, sınırsızdır ve $\operatorname{supp} \alpha$ ile ayrıktır. Demek ki onun üzerinde, dolayısıyla $\partial\Omega$ üzerinde de $u = 0$'dır. $F = g - u$ fonksiyonu $\overline\Omega$ üzerinde süreklidir, $\Omega$ üzerinde $\bar\partial F = \alpha - \alpha = 0$ ve $\partial\Omega$ üzerinde $F = f$'dir.
:::

Burada $n \ge 2$ iki kez kullanılır. $n = 1$ için teğetsel denklem yoktur ve $u$ çözümü kompakt destekli olmayabilir.

Tümleyen bağlantılı olmalıdır. $\{ 1 < \lvert z \rvert < 2 \}$ kabuğunun sınırında, iç küre üzerinde $f = 0$ ve dış küre üzerinde $f = 1$ olsun. Bu bir CR fonksiyonudur. $F$'nin var olduğunu varsayalım. $z = (z', z_n)$ yazın ve $1 < \lvert z' \rvert < 2$ olan bir $z'$'yü sabit tutun. $\lvert z' \rvert^2 + \lvert z_n \rvert^2 < 4$ olan bütün $z_n$'lerin diski kabuğun içinde, sınır çemberi ise dış kürededir. Demek ki maksimum ilkesi gereğince bu disk üzerinde $F = 1$'dir. Bu diskler boş olmayan bir açık kümeyi doldurur ve kabuk bağlantılıdır. Demek ki @thm:hsev-identity gereğince bütün kabuk üzerinde $F = 1$'dir ve $F$, iç küre üzerinde 0 değildir.

::: example ex:berg-boundary-sphere (Elle bulunan bir sınır değeri)
$c \in \mathbb{C}$ olsun ve $\mathbb{C}^2$'deki birim küre üzerinde $f = \bar z (z^2 + c \, w) + \lvert w \rvert^2 z$ olsun. Hangi $c$'ler için $f$'nin yuvara holomorf bir $F$ genişlemesi vardır? Küre üzerinde $f = z (\lvert z \rvert^2 + \lvert w \rvert^2) + c \, \bar z w = z + c \, \bar z w$'dir. @eq:berg-sphere-field içindeki $L$ ile $L f = c \, w^2$ elde ederiz. Demek ki $f$ yalnızca $c = 0$ için bir CR fonksiyonudur ve o zaman $F(z, w) = z$'dir.
:::

::: check chk:berg-bochner
1. İspat, $f$'nin teğetsel denklemleri sağladığını hangi adımda kullanır?
2. $\bar z w$, $\mathbb{C}^2$'nin birim küresi üzerinde, yuvarda holomorf olan bir fonksiyonun sınır değeri midir?
3. $\partial\Omega$ üzerinde $\bar\partial f_1 = 0$ olması ispat için neden yeterli değildir?
:::
