---
title: İspatın söylemediği şey
source: content/T8-diophantine-approximation/07-siegels-lemma/07-dsie-ineffective.md
source_hash: "ad220553"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ispatın, verilerden, burada $\alpha$ ve $\varepsilon$'dan, hesaplanabilen bir sayı olarak verdiği sınıra **etkin sınır** (effective bound) denir. $c(\alpha)$, $Q_0$ ve $m_0$ sayıları etkindir. Ama @prop:dsie-two-solutions öbür çözümleri $q_1^{m_0}$ ile sınırlar; burada $q_1$, büyük bir çözümün paydasıdır. İspat, $q_1$'in ne kadar büyük olduğunu ya da var olup olmadığını söylemez. Bu yüzden hiçbir adım, bütün paydalardan büyük olan bir sayı hesaplamaz.

## İyi kesirler birbirinden uzaktır

Çözümlerin sayısı ise başka bir konudur. Küçük paydalı iki farklı kesir birbirine yakın olamaz. Buna **boşluk ilkesi** (gap principle) denir.

::: lemma lem:dsie-gap (Boşluk ilkesi) {lean="none: a short computation that we state for this chapter only"}
$\alpha$ gerçek ve $\tau > 2$ olsun. $\frac pq \neq \frac{p'}{q'}$, @eq:dsie-tau eşitsizliğinin en sade biçimde yazılmış ve $q \leq q'$ koşulunu sağlayan iki çözümü olsun. O zaman
$$ q' > \tfrac12q^{\tau-1} . $$ {#eq:dsie-gap}
:::

::: proof
$pq' - p'q$ tam sayısı $0$ değildir. Bu yüzden
$$ \frac1{qq'} \leq \left\lvert\frac pq - \frac{p'}{q'}\right\rvert < \frac1{q^\tau} + \frac1{q'^\tau} \leq \frac2{q^\tau} . $$
$\frac12q^\tau q'$ ile çarpın.
:::

$\tau - 1 > 1$ olduğundan, büyük çözümlerin $\log q$ sayıları en az geometrik olarak büyür; bu yüzden @fig:dsie-gaps $\log\log q$ ölçeğini kullanır.

::: figure fig:dsie-gaps {fig=t8-dsie-gaps width=0.85}
$\tau = 2.2$ ve $\alpha = \sqrt[3]{2}$, $\sqrt[3]{3}$, $\sqrt[3]{5}$ için çözümlerin $2 \leq q \leq 10^{12}$ paydaları, $\log\log q$ ölçekli bir doğru üzerinde. $q > 32$ için $q$'dan $\frac12q^{\tau-1}$'e bir çubuk uzanır; ilk çubuklar o kadar kısadır ki noktaları onları gizler. @lem:dsie-gap gereğince sonraki çözüm çubuğun ötesindedir.
:::

::: corollary cor:dsie-count (Çözümlerin sayısı) {lean="none: rests on Thue's theorem"}
$\alpha$, $\varepsilon \leq 1$, $Q_0$ ve $m_0$, @prop:dsie-two-solutions içindeki gibi olsun. O zaman @eq:dsie-thue eşitsizliğinin en sade biçimde en çok
$$ 2Q_0 + 1 + \frac{\log m_0}{\log\frac32} $$ {#eq:dsie-count}
çözümü vardır.
:::

::: proof
$q < Q_0$ için $p$ sayısı, uzunluğu $2q^{1-\tau} \leq 2$ olan bir açık aralıktaki bir tam sayıdır. Bu yüzden her $q$ için en çok iki, toplamda da en çok $2Q_0$ çözüm vardır.

Şimdi $q \geq Q_0$ olan çözümleri alalım. $\tau - 1 \geq \frac32 + \varepsilon$ olur ve @eq:dsie-q-zero gereğince $Q_0^\varepsilon \geq 2$ olur. Bu yüzden bunlardan $q \leq q'$ olan ikisi için boşluk ilkesi $q' > q^{3/2}$ verir. Paydaları $q_1 < q_2 < \dots$ olsun. O zaman $q_i \geq q_1^{(3/2)^{i-1}}$ olur. @prop:dsie-two-solutions gereğince $q_i < q_1^{m_0}$ eşitsizliği $i \geq 2$ için geçerlidir. Dolayısıyla ortaya çıkan her $i$ için $(\frac32)^{i-1} < m_0$ olur ve bunlardan en çok $1 + \log m_0/\log\frac32$ tane vardır.
:::

::: example ex:dsie-count (2.6 üssüyle 2'nin küpkökü)
@ex:dsie-constants gereğince $m_0 = 53$ olur, bu yüzden $q \geq Q_0$ olan en çok $10$ çözüm vardır. Boşluk ilkesi $Q_0$'ın altında da işler. $4 \leq q < Q_0$ olan çözümler için $u_i = \log_2q_i - \frac53$ olsun. O zaman $u_{i+1} > \frac85u_i$ ve $u_1 \geq \frac13$ olur, öte yandan $\log_2Q_0 < 167\,490$ olur. Bu, geriye en çok $28$ çözüm bırakır. $q \leq 3$ için $\frac11$ ve $\frac21$ olmak üzere iki çözüm vardır. Toplam en çok $40$'tır. Üçünü biliyoruz: $\frac11$, $\frac21$ ve $\frac54$. Teoremimiz bin basamaklı bir dördüncüyü dışlamaz. Etkin bir sınır ise dışlar: Bennett $\lvert\sqrt[3]{2} - p/q\rvert > \frac14q^{-5/2}$ olduğunu ispatladı [@bennett1997]. Bu yüzden her çözümde $q < 4^{10}$ olur ve yakınsayanlar arasında yapılan bir arama yalnızca bu üçünü bulur.
:::

## Büyüklük hakkında bilinenler

$\sqrt[3]{2}$ ve başka bazı sayılar için başka yöntemler, üssü dereceden küçük olan etkin sınırlar verir (Bölüm 10). Baker teoremi, derecesi $n \geq 3$ olan her $\alpha$ için $n$'nin biraz altında etkin bir üs verir. Genel bir $\alpha$ ve $\frac n2 + 1$'in üstündeki her üs için ya da $2$'nin üstündeki her üs için, hakemli literatürde etkin bir sınır bilmiyoruz (24 Aralık 2026). 11 Aralık 2026 tarihli bir ön baskı, Vojta'nın yükseklik sanısının sayı cisimleri üzerinde etkin bir biçimini öne sürüyor [@openai2026al]. Bu ön baskı hakemden geçmemiştir. Bunun Roth teoreminde hesaplanabilir bir sabit de vereceği bizim yorumumuzdur ve bu kitaptaki hiçbir şey buna dayanmaz.

::: check chk:dsie-ineffective
1. Bir arkadaşınız şöyle diyor: “$\varepsilon = \frac1{10}$ alın, $Q_0$'ı hesaplayın ve bütün $q < Q_0$ değerlerini deneyin. O zaman bütün çözümleri elde edersiniz.” Yanlış olan nedir?
2. $\tau = 3$ olsun ve $\frac pq$, $q = 1000$ olan bir çözüm olsun. Sonraki çözüm nerede olabilir?
3. Liouville teoreminden $q^{\tau - n}$ için elde edilen $1/c(\alpha)$ sınırı etkin midir?
:::
