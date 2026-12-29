---
title: Çözülebilirlik
source: content/N24-integral-equations/07-singular-equations/04-siec-solvability.md
source_hash: "77cda1f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi $f$ için $A\varphi = f$'nin bir çözümü vardır? Bir matris için cevap devrik matrisi kullanır: $f$, $A^{\mathsf T}\psi = 0$ olan bütün $\psi$'ler için $f^{\mathsf T}\psi = 0$'ı sağlamalıdır. Burada eşleme, karmaşık $dt$ ile ve karmaşık eşlenik olmadan, $\int_\Gamma \varphi\psi \, dt$'dir. Bu eşleme için $S$, @eq:plem-pairing gereğince $-S$ olur.

## Devrik denklem

$A = aI + bS + K$, sürekli $a$ ve $b$ ile ve zayıf tekilliği olan bir $k$ çekirdeğiyle, @eq:siec-operator içindeki operatör olsun. Buna karşılık gelen **devrik tekil denklem** (transposed singular equation), $A^{\mathsf T}\psi = g$'dir; burada
$$ (A^{\mathsf T}\psi)(t) = a(t) \, \psi(t) - \frac{1}{\pi i} \operatorname{PV} \int_\Gamma \frac{b(\tau) \, \psi(\tau)}{\tau - t} \, d\tau + \int_\Gamma k(\tau, t) \, \psi(\tau) \, d\tau , $$ {#eq:siec-transposed}
kısaca $A^{\mathsf T}\psi = a\psi - S(b\psi) + K^{\mathsf T}\psi$'dir. $b$ katsayısı şimdi integralin içindedir. $\varphi, \psi \in L^2(\Gamma)$ için
$$ \int_\Gamma (A\varphi) \, \psi \, dt = \int_\Gamma \varphi \, (A^{\mathsf T}\psi) \, dt . $$ {#eq:siec-transpose-pairing}
$S$'li terim için bu, $\psi$ yerine $b\psi$ ile @eq:plem-pairing eşitliğidir ve @thm:plem-l2 onu $L^2(\Gamma)$ üzerinde verir. $K$'li terim için Fubini teoremidir. Çift katlı integral mutlak yakınsar, çünkü Schur testi (@prop:bop-schur) gereğince $|k|$, $L^2(\Gamma)$ üzerinde sınırlı bir operatör verir.

::: theorem thm:siec-solvability (Tekil bir denklemin çözülebilirliği) {lean="none: rests on the operator S, which is not in Mathlib"}
$a$ ve $b$, $\Gamma$ üzerinde sürekli, her $t \in \Gamma$ için $a(t)^2 \ne b(t)^2$ olsun ve $k$ zayıf tekilliği olan bir çekirdek olsun.

1. $A$'nın ve $A^{\mathsf T}$'nin $L^2(\Gamma)$'daki sıfır uzayları sonlu boyutludur.
2. $f \in L^2(\Gamma)$ için $A\varphi = f$ denkleminin $L^2(\Gamma)$'da ancak ve ancak aşağıdaki koşul sağlanıyorsa bir çözümü vardır:
$$ \int_\Gamma f(t) \, \psi(t) \, dt = 0 \qquad \text{şunu sağlayan her } \psi \in L^2(\Gamma) \text{ için: } A^{\mathsf T}\psi = 0 . $$ {#eq:siec-condition}
3. $\operatorname{ind} A = \dim \ker A - \dim \ker A^{\mathsf T}$'dir ve bu sayı $K$'ye bağlı değildir.
:::

::: proof
$A$'nın görüntüsü kapalıdır, dolayısıyla onu ortogonal tümleyeni belirler. Yalnızca iç çarpım ile eşleme arasında çeviri yapmamız gerekir.

$\langle \varphi, \chi \rangle = \int_\Gamma \varphi \bar\chi \, |dt|$ olsun ve $\theta$ birim teğet vektör olsun; böylece $dt = \theta \, |dt|$ ve $|\theta| = 1$'dir. $J\psi = \overline{\theta\psi}$ koyun. $J$ dönüşümü eşlenik doğrusaldır, normu korur ve $J^2 = I$'dır. Ayrıca $\int_\Gamma \varphi\psi \, dt = \langle \varphi, J\psi \rangle$'dir. Demek ki @eq:siec-transpose-pairing, bütün $\varphi$ ve $\psi$'ler için $\langle A\varphi, J\psi \rangle = \langle \varphi, JA^{\mathsf T}\psi \rangle$ der. Buradan
$$ A^* J = J A^{\mathsf T} , \qquad \ker A^* = J(\ker A^{\mathsf T}) . $$ {#eq:siec-adjoint}

@thm:siec-fredholm gereğince $A$'nın $R$ görüntüsü kapalıdır ve koboyutu sonludur. Bir $\chi$ fonksiyonu $R$'ye ancak ve ancak bütün $\varphi$'ler için $\langle \varphi, A^*\chi \rangle = 0$ ise, yani $A^*\chi = 0$ ise ortogonaldir. Demek ki $R^\perp = \ker A^*$'dır ve @prop:hilb-perp-perp gereğince $R = (R^\perp)^\perp = (\ker A^*)^\perp$'dir. @eq:siec-adjoint ile, ancak ve ancak bütün $\psi \in \ker A^{\mathsf T}$ için $\langle f, J\psi \rangle = \int_\Gamma f\psi \, dt$ sayısı 0 ise $f \in R$'dir. Bu, 2. maddedir.

@thm:siec-fredholm gereğince $A$'nın sıfır uzayının boyutu sonludur. Kapalı $R$ alt uzayının koboyutu $\dim R^\perp = \dim \ker A^* = \dim \ker A^{\mathsf T}$'dir, çünkü $J$ birebirdir ve doğrusal bağımsız fonksiyonları doğrusal bağımsız fonksiyonlara gönderir. Bu, madde 1'i ve 3. maddedeki formülü verir. @thm:siec-fredholm gereğince operatörün indeksi $K$'ye bağlı değildir.
:::

$b = 0$ ve $a = 1$ için bu, @thm:fdet-alternative teoreminin bir parçasıdır. Orada iki boyut eşittir, çünkü $I + K$ operatörünün indeksi 0'dır. Burada farklı olabilirler. Fritz Noether bunu 1920'de yayımladı [@noether1920f].

::: example ex:siec-solvability (Doğrusal katsayılar, yeniden)
$\Gamma$ birim çember ve $f = \sum f_n t^n \in L^2(\Gamma)$ olsun. Şu denklemi çözelim:
$$ (1 + t)\varphi + (1 - t)S\varphi = f . $$ {#eq:siec-linear}
$\varphi_+ = \sum_{n \ge 0} \varphi_n t^n$ ve $\varphi_- = \sum_{n < 0} \varphi_n t^n$ ile $\varphi = \varphi_+ + \varphi_-$ yazın. $a$ ve $b$ fonksiyonken de geçerli olan @eq:siec-split gereğince denklem şudur:
$$ 2\varphi_+ + 2t \, \varphi_- = f . $$
$t^n$'nin katsayılarını karşılaştırın. $t^0$ kuvveti iki terimde de ortaya çıkar:
$$ \varphi_n = \tfrac12 f_n \ (n \ge 1) , \qquad \varphi_0 + \varphi_{-1} = \tfrac12 f_0 , \qquad \varphi_{n-1} = \tfrac12 f_n \ (n \le -1) . $$ {#eq:siec-linear-solution}
Her $f$ için bir çözüm vardır ve çözümde bir serbest sabit bulunur. Sıfır uzayını $1 - \frac1t$ gerer. Teoremin 2. maddesi gereğince devrik denklemin sıfır uzayı $\{0\}$'dır. Demek ki $\operatorname{ind} A = 1$'dir.

Şimdi $b$'nin işaretini değiştirin, yani $(1 + t)\varphi - (1 - t)S\varphi = f$'yi çözün. Bu, $2t\varphi_+ + 2\varphi_- = f$'dir. Sol tarafta $t^0$'lı terim yoktur. Demek ki $f_0 = 0$ gereklidir. Bu sağlanıyorsa tam olarak bir çözüm vardır: $n \ge 0$ için $\varphi_n = \frac12 f_{n+1}$ ve $n < 0$ için $\varphi_n = \frac12 f_n$. Devrik operatör $A^{\mathsf T}\psi = (1 + t)\psi + S \big( (1 - t)\psi \big)$'dir. $\psi = \frac1t$ için $A^{\mathsf T}\psi = \frac1t + 1 + S \big( \frac1t - 1 \big) = 0$ elde ederiz ve @eq:siec-condition koşulu $\int_\Gamma \frac{f(t)}{t} \, dt = 2\pi i f_0 = 0$'dır. Demek ki $\operatorname{ind} A = -1$'dir.
:::

İki denklemin katsayıları birinci durumda $a + b = 2$, $a - b = 2t$; ikinci durumda $2t$, $2$'dir. $a + b = 2$ ve $a - b = 2t^m$ ile denklem $2\varphi_+ + 2t^m\varphi_- = f$'dir. $m \ge 0$ için $t^0, \ldots, t^{m-1}$ kuvvetleri iki terimde de ortaya çıkar. Demek ki sıfır uzayının boyutu $m$'dir ve her $f$'ye izin vardır. $m < 0$ için $t^m, \ldots, t^{-1}$ kuvvetleri eksiktir, dolayısıyla $|m|$ koşul vardır ve sıfır uzayında yalnızca 0 bulunur. İki durumda da operatörün indeksi $m$'dir. Bu, $t$, $\Gamma$'yı dolaşırken $\frac{a - b}{a + b}$'nin 0'ın çevresini kaç kez dolaştığıdır. @thm:rhpr-dominant bunu bütün eğriler ve Hölder sürekli katsayılar için ispatlar. Kısım 11.7, $L^2(\Gamma)$'da, sürekli katsayılar için, aynı sayıyı başka bir yolla bulur.

::: pitfall pit:siec-adjoint (Hangi karmaşık eşlenik?)
@eq:siec-condition koşulunda $dt$ vardır ve karmaşık eşlenik yoktur. Yay uzunluğu ve iç çarpımla koşul, $A^*\chi = 0$ olan bütün $\chi$'ler için $\int_\Gamma f \bar\chi \, |dt| = 0$'dır. Burada $A^* = JA^{\mathsf T}J$'dir ve genel bir eğri üzerinde $S^*$ ne $S$'dir ne de $-S$'dir. Eşlenik operatör için $-S$ yazılır ve aynı zamanda iç çarpım kullanılırsa sonuç yanlıştır.
:::

## Çözümler ne kadar pürüzsüzdür?

Teoremin çözümleri yalnızca $L^2(\Gamma)$'dadır. Pürüzsüz veriler için daha iyidirler. $k$ çekirdeği için köşegenin dışında süreklilikten fazlası gerekir. $k(t, \tau)$, $t \ne \tau$ için sürekliyse ve @eq:plem-weak-kernel içindeki iki sınırı da sağlıyorsa $k$'nin, $0 \le \beta < 1$ ve $0 < \lambda \le 1$ olmak üzere, $\beta$ ve $\lambda$ üsleriyle *Hölder türünden bir çekirdek* olduğunu söyleriz. Her $\beta > 0$ ve $\lambda = 1$ ile $\log|t - \tau|$ ve $b \in C^\alpha(\Gamma)$ için, $\beta = 1 - \alpha$ ve $\lambda = \alpha$ ile, $\frac{b(t) - b(\tau)}{\tau - t}$ örneklerdir (@ex:plem-commutator).

::: proposition prop:siec-regularity (Çözümler Hölder süreklidir) {lean="none: rests on the operator S, which is not in Mathlib"}
$0 < \alpha < 1$ olsun, $a, b, f \in C^\alpha(\Gamma)$ ve her $t$ için $a(t)^2 \ne b(t)^2$ olsun ve $k$, $\beta$ ve $\lambda$ üsleriyle Hölder türünden bir çekirdek olsun. $\varphi \in L^2(\Gamma)$, $a\varphi + bS\varphi + K\varphi = f$'yi sağlasın.

1. O zaman, ölçüsü 0 olan bir küme üzerinde bir değişiklikten sonra, $0 < \mu < \min(\lambda, 1 - \beta)$ olan her $\mu \le \alpha$ için $\varphi \in C^\mu(\Gamma)$'dır.
2. $K = 0$ ise $\varphi \in C^\alpha(\Gamma)$'dır.
:::

::: proof
Düzenlileştirici denklemi $\varphi = Bf - E\varphi$ biçimine getirir; burada $E$ bir integral operatörüdür. Planın dört adımı vardır. $E$'nin çekirdeğinin zayıf bir tekilliği vardır. Demek ki $\varphi$ sınırlıdır ve o zaman küçük bir üsle Hölder süreklidir. Sonunda üs, önermedekine yükselir. Bu ispatta $M$, $t$, $\tau$ ve $\varphi$'ye bağlı olmayan bir sayıdır. Her yerde başka bir sayı olabilir.

*Adım 1. Denklem.* @eq:siec-ba gereğince $\varphi = Bf - eb \big( [a, S] + [b, S]S \big)\varphi - BK\varphi$'dir. $S^2 = I$ olduğundan $[b, S]S = b - SbS = -S[b, S]$'dir. $B = e(aI - bS)$ ile bu şunu verir:
$$ \varphi = Bf - E\varphi , \qquad E = eb \, [a, S] + ea K - eb \, SL , \qquad L = [b, S] + K . $$ {#eq:siec-improve}
$e = \frac{1}{a^2 - b^2}$ fonksiyonu $C^\alpha(\Gamma)$'dadır. @lem:siec-commutator lemmasının ispatı gereğince, Lipschitz fonksiyonları yerine $C^\alpha$ ile, $[a, S]$ ve $[b, S]$'nin çekirdekleri $\frac{a(t) - a(\tau)}{\pi i(\tau - t)}$ ve $\frac{b(t) - b(\tau)}{\pi i(\tau - t)}$'dur. Bunlar $1 - \alpha$ ve $\alpha$ üsleriyle Hölder türündendir. $\beta_* = \max(\beta, 1 - \alpha)$ ve $\lambda_* = \min(\lambda, \alpha)$ koyun. O zaman $0 < \beta_* < 1$'dir. $\Gamma$ üzerindeki uzaklıklar sınırlıdır, dolayısıyla $L$'nin, $\beta_*$ ve $\lambda_*$ üsleriyle Hölder türünden bir $l$ çekirdeği vardır.

*Adım 2. $SL$'nin çekirdeği.* $SL$'nin $L^2(\Gamma)$ üzerinde, çekirdeği bir $q$ olan bir integral operatörü olduğunu ve şunu gösterelim:
$$ |q(t, \tau)| \le M \, |t - \tau|^{-\beta_*} . $$ {#eq:siec-composed}
$\varepsilon > 0$ ve $t \ne \tau$ için şöyle koyun:
$$ q_\varepsilon(t, \tau) = \frac{1}{\pi i} \int_{|\tau_1 - t| > \varepsilon} \frac{l(\tau_1, \tau)}{\tau_1 - t} \, d\tau_1 . $$
$r = |t - \tau|$ olsun. Bölgeyi $|\tau_1 - t| = \frac r2$'de keseriz.

- $|\tau_1 - t| < \frac r2$ için $l(\tau_1, \tau) = l(t, \tau) + \big( l(\tau_1, \tau) - l(t, \tau) \big)$ yazarız. Birinci terim, $l(t, \tau)$ çarpı $\frac{1}{\tau_1 - t}$'nin kesilmiş iki integralinin farkını verir. @prop:plem-principal-value içindeki madde 4 gereğince bu en çok $Mr^{-\beta_*}$'dır. İkinci terim en çok $M |\tau_1 - t|^{\lambda_*} r^{-\beta_* - \lambda_*}$'dır. $|\tau_1 - t|$'ye böldükten sonra $|\tau_1 - t| < \frac r2$ üzerindeki integrali en çok $M r^{\lambda_*} r^{-\beta_* - \lambda_*} = M r^{-\beta_*}$'dır.
- $|\tau_1 - t| \ge \frac r2$ ve $|\tau_1 - \tau| < \frac r2$ için integrand en çok $\frac{2M}{r} |\tau_1 - \tau|^{-\beta_*}$, integrali ise en çok $\frac Mr r^{1 - \beta_*}$'dır.
- Kalanda $|\tau_1 - t| \le |\tau_1 - \tau| + r \le 3 |\tau_1 - \tau|$'dur, dolayısıyla integrand en çok $M |\tau_1 - t|^{-1 - \beta_*}$'dır. $\beta_* > 0$ olduğundan $|\tau_1 - t| \ge \frac r2$ üzerindeki integrali en çok $M r^{-\beta_*}$'dır.

Demek ki bütün $\varepsilon$'lar için $|q_\varepsilon(t, \tau)| \le M r^{-\beta_*}$'dır ve aynı kestirimler $q(t, \tau) = \lim_{\varepsilon \to 0} q_\varepsilon(t, \tau)$ limitinin var olduğunu gösterir. Bu, @eq:siec-composed eşitsizliğidir. Şimdi $\varphi$ sınırlı olsun. @prop:plem-weak-kernel gereğince $L\varphi$ Hölder süreklidir, dolayısıyla
$$ (SL\varphi)(t) = \lim_{\varepsilon \to 0} \frac{1}{\pi i} \int_{|\tau_1 - t| > \varepsilon} \frac{(L\varphi)(\tau_1)}{\tau_1 - t} \, d\tau_1 = \lim_{\varepsilon \to 0} \int_\Gamma q_\varepsilon(t, \tau) \varphi(\tau) \, d\tau = \int_\Gamma q(t, \tau) \varphi(\tau) \, d\tau . $$
İkinci eşitlik, sabit bir $\varepsilon$ için Fubini teoremi, sonuncusu ise baskın yakınsaklıktır. İki taraf da $L^2(\Gamma)$ üzerinde sınırlı operatördür; sağ taraf Schur testi gereğince böyledir. Sınırlı fonksiyonlar yoğundur, dolayısıyla formül $L^2(\Gamma)$ üzerinde geçerlidir.

*Adım 3. $\varphi$ sınırlıdır.* $e$, $a$, $b$ fonksiyonları sınırlıdır ve @thm:plem-privalov gereğince $Bf \in C^\alpha(\Gamma)$ olduğundan $|Bf| \le M$'dir. Demek ki @eq:siec-improve ve @eq:siec-composed gereğince hemen hemen her $t$ için
$$ |\varphi(t)| \le M + (R|\varphi|)(t) , \qquad (Ru)(t) = \int_\Gamma \frac{M}{|t - \tau|^{\beta_*}} \, u(\tau) \, |d\tau| . $$
$R$'nin çekirdeği pozitiftir. Demek ki eşitsizliği kendi içinde yerine koyabiliriz. $m$ adımdan sonra $|\varphi| \le M + RM + \dots + R^{m-1}M + R^m|\varphi|$'dir. $R$'nin çekirdeğinin zayıf bir tekilliği vardır. @lem:fdet-regularity gereğince $R^m$'nin $L^2(\Gamma)$'yı $C(\Gamma)$'ya gönderdiği bir $m$ vardır. Buradan $\varphi$ sınırlıdır.

*Adım 4. Hölder sürekliliği.* Sınırlı $\varphi$ fonksiyonu için @prop:plem-weak-kernel gereğince $[a, S]\varphi$ ve $[b, S]\varphi$ fonksiyonları her $\mu < \alpha$ için $C^\mu(\Gamma)$'dadır ve her $\mu < \min(\lambda, 1 - \beta)$ için $K\varphi \in C^\mu(\Gamma)$'dır. @thm:plem-privalov gereğince aynısı, bu fonksiyonlara $S$ uygulanınca da geçerlidir. Demek ki @eq:siec-improve, her $\mu < \min(\alpha, \lambda, 1 - \beta)$ için $\varphi \in C^\mu(\Gamma)$ verir. $\alpha \geq \min(\lambda, 1 - \beta)$ ise bu, 1. maddedir. Öteki durumda ve madde 2 için geriye $\mu = \alpha$'ya ulaşmak kalır. O zaman $K$'li terimler $C^\alpha(\Gamma)$'dadır. Demek ki şunu göstermek yeter:

*Bir $0 < \mu < 1$ için $\varphi \in C^\mu(\Gamma)$ ise $[a, S]\varphi \in C^\alpha(\Gamma)$'dır ve aynısı $b$ için de doğrudur.* $t, t' \in \Gamma$ ve $h = |t - t'| > 0$ olsun ve $\int_\Gamma \frac{a(t) - a(\tau)}{\tau - t} \varphi(\tau) \, d\tau$'yu $t$'de ve $t'$'de ele alın. $|\tau - t| < 2h$ üzerindeki parçalar en çok $M \int_{|\tau - t| < 2h} \big( |\tau - t|^{\alpha - 1} + |\tau - t'|^{\alpha - 1} \big) |d\tau| \le M h^\alpha$'dır. Kalanda oranların farkı şudur:
$$ \frac{a(t) - a(\tau)}{\tau - t} - \frac{a(t') - a(\tau)}{\tau - t'} = \frac{a(t) - a(t')}{\tau - t'} + \big( a(t) - a(\tau) \big) \frac{t - t'}{(\tau - t)(\tau - t')} . $$
Orada $|\tau - t'| \ge \frac12 |\tau - t|$'dir. Demek ki son terim en çok $M h |\tau - t|^{\alpha - 2}$'dir ve $\alpha < 1$ olduğundan $|\tau - t| \ge 2h$ üzerindeki integrali en çok $M h \cdot h^{\alpha - 1}$'dir. Birinci terim şunu verir:
$$ \big( a(t) - a(t') \big) \int_{|\tau - t| \ge 2h} \frac{\varphi(\tau)}{\tau - t'} \, d\tau . $$
Çarpan en çok $M h^\alpha$'dır. Demek ki integral için $h$'ye bağlı olmayan bir sınır gerekir. $\varphi(\tau) = \varphi(t') + \big( \varphi(\tau) - \varphi(t') \big)$ yazın. Fark en çok $M \int_\Gamma |\tau - t'|^{\mu - 1} |d\tau| \le M$ verir. $\varphi(t')$ sayısı $\int_{|\tau - t| \ge 2h} \frac{d\tau}{\tau - t'}$ ile çarpılır. Paydada $t'$ yerine $t$ koyarsak hata en çok $\int_{|\tau - t| \ge 2h} \frac{2h}{|\tau - t|^2} |d\tau| \le M$'dir ve $\frac{1}{\tau - t}$'nin kesilmiş integralleri @prop:plem-principal-value içindeki madde 4 gereğince sınırlıdır. Demek ki farkın tamamı en çok $M h^\alpha$'dır.
:::

Çözümün üssü verilerinkinden küçük olabilir, çünkü $K$, $S$'den daha kötü bir operatör olabilir. $k(\tau, t)$ Hölder türündense önerme $A^{\mathsf T}\psi = g$ devrik denklemi için de geçerlidir. Gerçekten de $S(b\psi) = bS\psi - [b, S]\psi$'dir, dolayısıyla
$$ A^{\mathsf T}\psi = a\psi - bS\psi + [b, S]\psi + K^{\mathsf T}\psi . $$ {#eq:siec-transposed-form}
Bu, ek $[b, S]$ operatörüyle aynı biçimde bir denklemdir ve ispatın son parçası onu ele alır. Demek ki pürüzsüz veriler için çözümleri $L^2(\Gamma)$'da mı yoksa Hölder fonksiyonlarının bir uzayında mı aradığımız önemli değildir.

::: check chk:siec-solvability
1. $b = 0$, $a = 1$ olsun. @eq:siec-condition koşulunu $\varphi + K\varphi = f$ için yazın.
2. Birim çember üzerinde $2\varphi_+ + 2t^{-2}\varphi_- = f$ için $f$ hangi koşulu sağlamalıdır?
3. $A$ operatörünün indeksi 2'dir ve $\dim \ker A^{\mathsf T} = 1$'dir. Genel çözümde kaç serbest sabit vardır ve $f$ kaç koşul sağlar?
:::
