---
title: Birden çok parametre için Cramér-Rao alt sınırı
source: content/P7-mathematical-statistics/03-unbiased-estimation/05-unbi-cramer-rao.md
source_hash: "6429a0b4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her $\theta$ için $E_\theta T = \psi(\theta)$ olsun. Bu denklemin türevi, $T$'nin skorla kovaryansıdır. Büyük bir kovaryans büyük bir varyans gerektirir.

## Alt sınır

::: theorem thm:unbi-cramer-rao (Cramér-Rao alt sınırı) {lean="none: Mathlib has no Fisher information"}
Model bilgi koşullarını sağlasın. $T$, her $\theta_0 \in \Theta$ noktasının $E_\theta \lvert T \rvert^2$'nin sınırlı olduğu bir komşuluğu bulunan, $\mathbb{R}^m$ değerli bir istatistik ve $\psi(\theta) = E_\theta T$ olsun. O zaman $\psi$ sürekli türevlenebilirdir ve $\dot\psi(\theta) = E_\theta(T s_\theta^{\mathsf T})$'dir. $I = I(\theta)$ matrisinin tersinir olduğu her $\theta$ noktasında
$$ \operatorname{Cov}_\theta T \ge \dot\psi(\theta) \, I^{-1} \, \dot\psi(\theta)^{\mathsf T} . $$ {#eq:unbi-cramer-rao}
$\theta$ noktasında eşitlik ancak ve ancak $P_\theta$ altında hemen hemen kesin olarak $T = \psi(\theta) + \dot\psi(\theta) I^{-1} s_\theta$ ise geçerlidir.
:::

::: proof
@lem:unbi-interchange lemmasının 3. maddesini $T$'nin her koordinatına uygulayın. Bu, birinci iddiayı verir. $I$'nın tersinir olduğu bir $\theta$'yı sabitleyin. $\theta$'yı yazmıyoruz ve $W = T - \psi - \dot\psi I^{-1} s$ olsun. $E s = 0$ olduğundan $E W = 0$ ve $E(W s^{\mathsf T}) = \dot\psi - \dot\psi I^{-1} I = 0$ olur. Demek ki $T - \psi$, korelasyonsuz $W$ ve $\dot\psi I^{-1} s$ vektörlerinin toplamıdır ve şu geçerlidir:
$$ \operatorname{Cov} T = E \, W W^{\mathsf T} + \dot\psi \, I^{-1} \dot\psi^{\mathsf T} . $$ {#eq:unbi-pythagoras}
Birinci matris pozitif yarı tanımlıdır. Ancak ve ancak izi $E \lvert W \rvert^2$ sıfırsa, yani hemen hemen kesin olarak $W = 0$ ise $0$'dır.
:::

Bu, $L^2(P_\theta)$ içinde Pisagor teoremidir: $\dot\psi I^{-1} s_\theta$, $T - \psi(\theta)$'nın skorun gerdiği uzaya izdüşümüdür (@thm:lsp-projection).

$n$ bağımsız gözlem için $I$ yerine $nI$ koyun. Gerçek bir $\theta$ için bu, @thm:mle-cramer-rao içindeki alt sınırdır, ama burada $E_\theta T$'nin türevinin varlığı ispatlanmıştır. Gerçek bir $\theta$'nın yanlılığı $b(\theta)$ olan bir kestiricisi için $\psi(\theta) = \theta + b(\theta)$'dır. Demek ki eğimi $-2$ ile $0$ arasında olan bir yanlılık alt sınırı küçültür.

::: example ex:unbi-equality (Alt sınıra ne zaman ulaşılır)
@ex:unbi-expfam-information içindeki üstel ailede $T$ istatistiği $\psi(\eta) = \nabla A(\eta)$'nın bir yansız kestiricisidir. Burada $\dot\psi = \nabla^2 A = I$ ve $s_\eta = T - \psi(\eta)$'dır. Demek ki $I$'nın tersinir olduğu her $\eta$ için alt sınıra ulaşılır.

Tersine, sabit olmayan gerçek değerli bir $T$ bir aralığın her noktasında alt sınıra ulaşıyorsa, model $T$ istatistikli bir üstel ailedir (@exr:unbi-equality-family).
:::

## Bir rahatsız edici parametrenin bedeli

Sık sık parametrenin yalnızca bir $\theta_1$ parçası ilgimizi çeker, ama geri kalan $\theta_2$ de bilinmez. O zaman $\theta_2$'ye **rahatsız edici parametre** (nuisance parameter) denir.

$\theta = (\theta_1, \theta_2)$, $\theta_1 \in \mathbb{R}^{l}$ ve $1 \le l < k$ olsun. Skoru aynı biçimde $s_1$ ve $s_2$ parçalarına ayırın ve $I_{ij} = E_\theta \, s_i s_j^{\mathsf T}$, $I(\theta)$'nın blokları olsun. $I(\theta)$ tersinir olsun. O zaman pozitif tanımlıdır, $I_{11}$ ve $I_{22}$ de öyledir. $s_1$'in $s_2$ ile açıklanmayan parçası *etkin skor*dur:
$$ \tilde s_1 = s_1 - I_{12} I_{22}^{-1} s_2 . $$ {#eq:unbi-efficient-score}
Bunun kovaryans matrisi, $\theta_1$ için **etkin bilgi**dir (efficient information):
$$ I_{11 \cdot 2} = I_{11} - I_{12} I_{22}^{-1} I_{21} . $$ {#eq:unbi-efficient-information}

::: proposition prop:unbi-nuisance (Etkin bilgi) {lean="none: Mathlib has no Fisher information"}
Model bilgi koşullarını sağlasın ve $I(\theta)$ tersinir olsun.

1. $E_\theta \, \tilde s_1 s_2^{\mathsf T} = 0$'dır. Her $B$ matrisi için $E_\theta (s_1 - B s_2)(s_1 - B s_2)^{\mathsf T} \ge I_{11 \cdot 2}$ olur; eşitlik yalnızca $B = I_{12} I_{22}^{-1}$ için geçerlidir.
2. $I_{11 \cdot 2}$ tersinirdir ve tersi, $I(\theta)^{-1}$'in $\theta_1$'e karşılık gelen bloğudur. Demek ki $\psi(\theta) = \theta_1$ için @eq:unbi-cramer-rao, $\operatorname{Cov}_\theta T \ge I_{11 \cdot 2}^{-1}$ demektir.
3. $I_{11 \cdot 2}^{-1} \ge I_{11}^{-1}$'dir ve ikisi ancak ve ancak $I_{12} = 0$ ise eşittir.
:::

::: proof
$B_0 = I_{12} I_{22}^{-1}$ olsun.

1. $E_\theta \, \tilde s_1 s_2^{\mathsf T} = I_{12} - B_0 I_{22} = 0$'dır. $s_1 - B s_2 = \tilde s_1 + (B_0 - B) s_2$ olduğundan matris $I_{11 \cdot 2} + (B_0 - B) I_{22} (B_0 - B)^{\mathsf T}$'dir. Son terim pozitif yarı tanımlıdır ve yalnızca $B = B_0$ için $0$'dır, çünkü $I_{22}$ pozitif tanımlıdır.
2. Bloklarla $C = \begin{pmatrix} 1 & -B_0 \\ 0 & 1 \end{pmatrix}$ olsun. O zaman $C s_\theta = (\tilde s_1, s_2)$ olur, bu yüzden madde 1 $C \, I \, C^{\mathsf T} = \operatorname{diag}(I_{11 \cdot 2}, I_{22})$ verir. Soldaki bütün matrisler tersinirdir, bu yüzden $I_{11 \cdot 2}$ tersinirdir. Buradan $I^{-1} = C^{\mathsf T} \operatorname{diag}(I_{11 \cdot 2}^{-1}, I_{22}^{-1}) \, C$ çıkar ve bunun birinci bloğu $I_{11 \cdot 2}^{-1}$'dir. $\theta \mapsto \theta_1$ dönüşümünün türevi bloklarla $(1, 0)$'dır, bu yüzden alt sınır bu bloktur.
3. @eq:unbi-efficient-information gereğince $I_{11 \cdot 2} \le I_{11}$'dir. Pozitif tanımlı matrisler için $A \le D$ ise $D^{-1} \le A^{-1}$ olur. Eşitlik $B_0 I_{22} B_0^{\mathsf T} = 0$, dolayısıyla $B_0 = 0$ ve $I_{12} = 0$ demektir.
:::

$\theta_2$ biliniyorsa $\theta_1$ için alt sınır $I_{11}^{-1}$'dir.

$N(\mu, \sigma^2)$ için $\mu$'ye göre skor $x - \mu$'nün tek fonksiyonudur, $\sigma$'ya göre skor ise çift fonksiyonudur. Çarpımlarının ortalaması $0$'dır. Demek ki konum ve ölçek birbirine hiçbir bedel ödetmez.

::: example ex:unbi-gamma (Bir gama dağılımının şekli ve ölçeği)
Şekli $a > 0$ ve ölçeği $b > 0$ olan gama dağılımının $x > 0$ için yoğunluğu $\frac{x^{a - 1} e^{-x/b}}{\Gamma(a) \, b^a}$'dır. Model $a$ ve $-\frac1b$ parametrelerine göre bir üstel ailedir, bu yüzden bilgi koşullarını sağlar (@ex:unbi-expfam-information ve @prop:unbi-information-rules). Skorlar $s_a = \ln \frac xb - (\ln \Gamma)'(a)$ ve $s_b = \frac{x}{b^2} - \frac ab$'dir. Trigama fonksiyonu $v = (\ln \Gamma)''$ ile
$$ I(a, b) = \begin{pmatrix} v(a) & \frac1b \\ \frac1b & \frac{a}{b^2} \end{pmatrix} , \quad I_{11 \cdot 2} = v(a) - \frac{1}{b} \cdot \frac{b^2}{a} \cdot \frac1b = v(a) - \frac1a . $$ {#eq:unbi-gamma}
Burada $\operatorname{Var} s_a$, $A$'nın $a$'ya göre ikinci türevidir ve $\operatorname{Var} s_b = \frac{ab^2}{b^4}$'tür. @lem:unbi-interchange gereğince $E \, X = ab$'nin $a$'ya göre türevi olan $b$, $E(X s_a)$'ya eşittir, bu yüzden $E \, s_a s_b = \frac{b}{b^2}$ olur.

| $a$ | $v(a)$ | $v(a) - \frac1a$ | varyans için çarpan |
| --- | --- | --- | --- |
| $1$ | $1.6449$ | $0.6449$ | $2.55$ |
| $2$ | $0.6449$ | $0.1449$ | $4.45$ |
| $5$ | $0.2213$ | $0.0213$ | $10.4$ |

$a = 5$ ve bilinmeyen bir ölçek için, aynı alt sınır için yaklaşık on katı kadar değer gerekir (@fig:unbi-score-projection, @fig:unbi-ellipses).
:::

::: figure fig:unbi-score-projection {fig=p7-unbi-score-projection width=0.7}
$a = 2$ ve $b = 1$ olan gama dağılımının skorları, $L^2$ içinde vektörler olarak. Uzunluklar standart sapmalardır. $s_a$ skorunun uzunluğu $0.803$, $s_b$ ile açısı $28.3°$'dir. $s_b$'ye ortogonal olan parçası, uzunluğu $0.381$ olan etkin skor $\tilde s_a$'dır.
:::

::: figure fig:unbi-ellipses {fig=p7-unbi-ellipses width=1.0 panels=3}
$b = 1$ olan gama dağılımı için $\{z : z^{\mathsf T} I(a, b) z \le 1\}$ elipsleri: (a) $a = 1$, (b) $a = 2$, (c) $a = 5$. Kesikli doğrular $\pm I_{11 \cdot 2}^{-1/2}$ noktalarındadır; bu, $b$ bilinmediğinde standart sapma için alt sınırdır. Kalın doğru parçasının yarı uzunluğu $I_{11}^{-1/2}$'dir; bu, bilinen bir $b$ için alt sınırdır.
:::

::: check chk:unbi-cramer-rao
1. $\theta \in \mathbb{R}^2$ için $I = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ olsun. $\theta_2$ bilindiğinde ve bilinmediğinde $\theta_1$'in bir yansız kestiricisinin varyansı için alt sınırlar nedir?
2. Aynı matris için $\theta_1 - \theta_2$'nin alt sınırını bulun.
3. $X$'in dağılımı $N(\theta, 1)$ ve $0 < c < 1$ olsun. $cX$'in varyansı $\frac{1}{I} = 1$'in altındadır. Bu neden @thm:unbi-cramer-rao ile çelişmez?
:::
