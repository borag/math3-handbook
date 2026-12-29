---
title: Etkin kestiriciler
source: content/P7-mathematical-statistics/12-convolution-theorem/07-cvlm-efficient.md
source_hash: "ec4ca80c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Küçük bir hata farkıyla yalnızca bir tane düzenli kestirici sınıra ulaşır. Klasik koşullar altında olabilirlik denkleminin tutarlı bir sıfırı böyle bir kestiricidir.

## Tek bir etki fonksiyonu

$\psi$ için $\theta_0$'da **asimptotik etkin kestirici**ler (asymptotically efficient estimators), $\psi$ için $\theta_0$'da $L = N(0, \Sigma)$ limit dağılımıyla düzenli olan kestiricilerdir. Demek ki @thm:cvlm-convolution içindeki $M$ gürültüsü, $0$ noktasındaki $1$ kütlesidir. @eq:cvlm-regular-loss gereğince, düzenli kestiriciler arasında, her çanak biçimli kayıp için limitteki ortalama kayıpları en küçüktür. @cor:cvlm-attained gereğince sınırlı ve sürekli kayıplar için minimaks sınırına ulaşırlar.

::: theorem thm:cvlm-best-regular (Etkin etki fonksiyonu) {lean="none: rests on thm:cvlm-convolution"}
Kısım 12.2'nin çerçevesinde $I$ tersinir olsun. $T_n$ kestiricileri, $\psi$ için $\theta_0$'da ancak ve ancak $\theta_0$ altında şu geçerliyse asimptotik etkindir:
$$ \sqrt n \, (T_n - \psi(\theta_0)) = \frac{1}{\sqrt n} \sum_{i=1}^n \dot\psi I^{-1} s(X_i) + o_P(1) . $$ {#eq:cvlm-efficient}
:::

::: proof
$T_n$ asimptotik etkin olsun. O zaman @eq:cvlm-split içindeki $R$'nin $0$'da $1$ kütlesi vardır. Demek ki $\sqrt n \, (T_n - \psi(\theta_0)) - \dot\psi I^{-1} \Delta_n$ dağılımda, dolayısıyla olasılıkta da, $0$'a yakınsar. Bu, @eq:cvlm-efficient eşitliğidir.

@eq:cvlm-efficient geçerli olsun. O zaman $T_n$, $a = \dot\psi I^{-1} s$ ile asimptotik doğrusaldır ve şunlar sağlanır:
$$ E_{\theta_0} [a \, s^{\mathsf T}] = \dot\psi I^{-1} I = \dot\psi , \qquad E_{\theta_0} [a \, a^{\mathsf T}] = \dot\psi I^{-1} I \, I^{-1} \dot\psi^{\mathsf T} = \Sigma . $$
@prop:cvlm-linear-regular gereğince $T_n$, $L = N(0, \Sigma)$ ile düzenlidir.
:::

$\dot\psi I^{-1} s$ fonksiyonuna **etkin etki fonksiyonu** (efficient influence function) denir. İki $T_n$ ve $T_n'$ asimptotik etkin kestiricisi için $\theta_0$ altında olasılıkta $\sqrt n \, (T_n - T_n') \to 0$ olur. Bitişiklik gereğince aynısı her $\theta_0 + h/\sqrt n$ altında geçerlidir.

## En çok olabilirlik

::: theorem thm:cvlm-mle-efficient (En çok olabilirliğin etkinliği) {lean="none: Mathlib has no statistical models"}
Model, $\theta_0$ çevresindeki bir yuvarda @def:unbi-regular içindeki bilgi koşullarını sağlasın ve skor, $P_{\theta_0}$ altında $\theta_0$'da @def:mzes-classical içindeki klasik koşulları sağlasın.

1. $\theta_0$ altında olasılıkta $\hat\theta_n \to \theta_0$ ve $P_n s_{\hat\theta_n} = o_P(1/\sqrt n)$ olsun. O zaman $\hat\theta_n$, $\theta$ için $\theta_0$'da asimptotik etkindir.
2. $\theta_0$ altında $\sqrt n \, (\tilde\theta_n - \theta_0) = O_P(1)$ olsun. O zaman $\tilde\theta_n$'den başlayan, $\psi_\theta = s_\theta$ ile elde edilen @eq:mzes-one-step tek adımlı kestiricisi, $\theta$ için $\theta_0$'da asimptotik etkindir.
3. $\hat\theta_n$, $\theta$ için $\theta_0$'da asimptotik etkin ve $\psi$, $\theta_0$'da türevlenebilir ise $\psi(\hat\theta_n)$, $\psi$ için $\theta_0$'da asimptotik etkindir.
:::

::: proof
Yuvarda @prop:cgla-dqm-sufficient gereğince model $\theta_0$'da, $s = s_{\theta_0}$ skoruyla, karesel ortalamada türevlenebilirdir. $I$ bilgisi tersinirdir, çünkü klasik koşulların $V$ matrisidir (@cor:mzes-mle).

1. @eq:mzes-mle-law gereğince $\sqrt n \, (\hat\theta_n - \theta_0) = I^{-1} \Delta_n + o_P(1)$'dir. Bu, $\dot\psi = \mathbf{1}_k$ olan $\psi(\theta) = \theta$ için @eq:cvlm-efficient eşitliğidir.
2. @thm:mzes-one-step gereğince tek adımlı kestirici aynı eşitliği sağlar.
3. @eq:cvlm-efficient gereğince $\hat\theta_n - \theta_0 = O_P(1/\sqrt n)$'dir. Türev, $\sqrt n \, (\psi(\hat\theta_n) - \psi(\theta_0)) = \dot\psi \sqrt n \, (\hat\theta_n - \theta_0) + o_P(1)$ verir. @eq:cvlm-efficient eşitliğini yerine koyun.
:::

Yuvardaki bir en çok olabilirlik kestiricisi $P_n s_{\hat\theta_n} = 0$ eşitliğini sağlar. Önce tutarlı olduğu gösterilmelidir; Kısım 5.3'te bunun için teoremler vardır. Koşullar olmadan iddia doğru olmayabilir. $(0, \theta)$ üzerindeki düzgün dağılımlar için hız $\sqrt n$ bile değildir (@exr:cvlm-uniform).

*Bayes kestiricileri.* @thm:brvm-bayes-estimators teoreminin koşulları altında, $\mathbb{R}^k$'de sabit bir $b \ne 0$ vektörü için, $b^{\mathsf T} \theta$'nın sonsal ortancası @eq:cvlm-efficient eşitliğini sağlar. Önselin ortalaması sonluysa sonsal ortalama da onu sağlar. Demek ki bu kestiriciler $\theta_0$'da asimptotik etkindir.

## Bir rahatsız edici parametrenin bedeli

$\theta = (\theta_1, \theta_2)$ ve ilgilenilen parametre $\theta_1$ olsun. Demek ki $\psi(\theta) = \theta_1$ ve bloklarla $\dot\psi = (1, 0)$'dır. $s = (s_1, s_2)$ ve $I$'yı aynı bloklarla yazın. $\theta_1$ için **etkin skor** (efficient score), @eq:unbi-efficient-score içindeki $\tilde s_1$ fonksiyonudur:
$$ \tilde s_1 = s_1 - I_{12} I_{22}^{-1} s_2 , \qquad E_{\theta_0} \, \tilde s_1 \tilde s_1^{\mathsf T} = I_{11 \cdot 2} . $$ {#eq:cvlm-efficient-score}
Bu, $s_1$'in $s_2$ ile korelasyonsuz olan parçasıdır. Blok biçimindeki ters matris formülü (@prop:unbi-nuisance) gereğince $I^{-1}$'in ilk blok satırı $I_{11 \cdot 2}^{-1} (1, \, - I_{12} I_{22}^{-1})$'dir. Demek ki $\theta_1$ için etkin etki fonksiyonu ve sınır şunlardır:
$$ \dot\psi I^{-1} s = I_{11 \cdot 2}^{-1} \, \tilde s_1 , \qquad \Sigma = I_{11 \cdot 2}^{-1} . $$ {#eq:cvlm-nuisance}
$\theta_2$ biliniyorsa skor $s_1$, sınır $I_{11}^{-1}$'dir.

::: example ex:cvlm-gamma (Bir gama dağılımının şekli)
Verinin dağılımı, şekil parametresi $a = 2$ ve ölçek parametresi $b$ olan gama dağılımı olsun. @eq:unbi-gamma gereğince, $v$ trigama fonksiyonu olmak üzere, $I_{11} = v(2) = 0.6449$ ve $I_{11 \cdot 2} = v(2) - \frac12 = 0.1449$'dur. Şekil parametresinin kestiricileri için üç limit varyansı şunlardır:

| kestirici | varyans |
| --- | --- |
| etkin, ölçek biliniyor | $1/v(2) = 1.551$ |
| etkin, ölçek bilinmiyor | $1/(v(2) - \frac12) = 6.900$ |
| $\bar X^2$'nin örneklem varyansına bölümü | $2 a (a + 1) = 12$ |

Son değer @exr:mzes-gamma-shape alıştırmasından gelir. Bu moment kestiricisi iki örneklem ortalamasının pürüzsüz bir fonksiyonudur. Demek ki asimptotik doğrusaldır ve @lem:unbi-interchange ile zincir kuralı gereğince @eq:cvlm-condition koşulunu sağlar. Varyansı $12 - 6.900 = 5.100$ olan bir gürültüyle düzenlidir.
:::

::: check chk:cvlm-efficient
1. $N(\theta, 1)$ modelinde $T_n = \bar X + n^{-3/4}$ olsun. $T_n$ asimptotik etkin midir?
2. $I_{12} = 0$ olsun. Etkin skor nedir ve $\theta_2$'yi bilmemenin bedeli nedir?
3. $k = 1$ olmak üzere $T_n$, $\theta$ için $\theta_0 = 0$'da asimptotik etkindir. $\cos T_n$, $0$'da hangi $\psi$ için asimptotik etkindir ve $\Sigma$ nedir?
:::
