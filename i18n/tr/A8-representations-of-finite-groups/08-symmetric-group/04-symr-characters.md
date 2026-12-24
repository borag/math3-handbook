---
title: "İndirgenemez karakterler"
source: content/A8-representations-of-finite-groups/08-symmetric-group/04-symr-characters.md
source_hash: "e60a30dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S_n$'nin işaret karakteri için $\varepsilon = \operatorname{sgn}$ yazın. Bir $\mu$ bölüntüsü için, $\psi = 1$ ve $\varphi = \varepsilon$ ile @prop:indr-push-pull çarpım formülü şunu verir:
$$ \varepsilon\xi^\mu = \varepsilon \cdot \operatorname{Ind}_{S_\mu}^{S_n} 1 = \operatorname{Ind}_{S_\mu}^{S_n}(\operatorname{Res}_{S_\mu}\varepsilon) . $$
Demek ki $\varepsilon\xi^\mu$, $S_\mu$'nün işaret karakterinden indüklenir. Bu kısım $\xi^\lambda$'yı $\varepsilon\xi^{\mu'}$ ile Mackey formülü yardımıyla karşılaştırır ve yanıt $S_n$'nin her indirgenemez karakterini adlandırır.

## Young alt gruplarının çift yan kümeleri

@sec:symr-young-modules kısmındaki gibi, $\lambda$'nın blokları $R_1, \dots, R_k$, $\nu$'nün blokları $B_1, \dots, B_l$ olsun. $s \in S_n$ için $A(s)$, elemanları şunlar olan $k \times l$ matris olsun:
$$ A(s)_{ij} = |s(R_i) \cap B_j| . $$
$A(s)$'nin $i$ satırının toplamı $|s(R_i)| = \lambda_i$, $j$ sütununun toplamı $|B_j| = \nu_j$'dir.

::: lemma lem:symr-double-cosets (Young alt gruplarının çift yan kümeleri) {lean="none: the statement is a combinatorial fact about partitions and fillings, whose proof is long and left to a later pass"}
$\lambda$ ve $\nu$, $n$'nin bölüntüleri olsun.

1. $S_\nu s S_\lambda \mapsto A(s)$ kuralı, $S_\nu \backslash S_n / S_\lambda$'dan, satır toplamları $\lambda_1, \dots, \lambda_k$ ve sütun toplamları $\nu_1, \dots, \nu_l$ olan, negatif olmayan tam sayılardan oluşan matrislerin kümesine birebir örten bir dönüşümdür.
2. $S_\nu \cap sS_\lambda s^{-1}$ grubu, her $s(R_i) \cap B_j$ kümesini kendi üzerine götüren permütasyonlardan oluşur. Mertebesi $\prod_{i, j} A(s)_{ij}!$'dir.
:::

::: proof
1. $x \in S_\nu$ ve $h \in S_\lambda$ olsun. O zaman $(xsh)(R_i) = x(s(R_i))$ olur ve $x$, $B_j$'yi kendi üzerine götürür, dolayısıyla $|xs(R_i) \cap B_j| = |s(R_i) \cap B_j|$ olur. Demek ki kural iyi tanımlıdır. $A(s) = A(t)$ olsun. Her $j$ için, $i = 1, \dots, k$ olmak üzere $s(R_i) \cap B_j$ kümeleri ve $t(R_i) \cap B_j$ kümeleri $B_j$'yi aynı büyüklükte parçalara ayırır. Demek ki bütün $i$ ve $j$'ler için $s(R_i) \cap B_j$'yi $t(R_i) \cap B_j$ üzerine götüren bir $x \in S_\nu$ vardır. O zaman her $i$ için $xs(R_i) = t(R_i)$ olur, dolayısıyla $h = t^{-1}xs$, $S_\lambda$'dadır ve $t = xsh^{-1}$, $S_\nu sS_\lambda$'dadır. Demek ki kural birebirdir. Toplamları verilenler olan bir $A$ matrisi için her $B_j$'yi $|P_{ij}| = A_{ij}$ olan $P_{ij}$ parçalarına ayırın ve $Q_i = \bigcup_j P_{ij}$ alın. O zaman $|Q_i| = \lambda_i$'dir, dolayısıyla $s(R_i) = Q_i$ olan bir $s$ vardır ve $A(s) = A$ olur.
2. $sS_\lambda s^{-1}$ grubu, bütün $s(R_i)$ kümelerinin sabitleyenidir. Bir permütasyon ancak ve ancak bütün $s(R_i)$ ve $B_j$ kümelerinin kesişimlerinin hepsini küme olarak sabit bırakıyorsa bütün $s(R_i)$'leri ve bütün $B_j$'leri küme olarak sabit bırakır. Her kesişimin permütasyonları serbestçe seçilebilir; bu da mertebeyi verir.
:::

## Ortak bileşen

::: theorem thm:symr-unique-common (Tek bir ortak bileşen) {lean="none: the proof needs the inner products of the Young permutation characters and the construction of the characters chi^lambda, which is long and left to a later pass"}
$\lambda$ ve $\mu$, $n$'nin bölüntüleri olsun.

1. $\langle \xi^\lambda, \varepsilon\xi^{\mu'} \rangle$, elemanları $0$ ve $1$, satır toplamları $\lambda_1, \lambda_2, \dots$ ve sütun toplamları $\mu'_1, \mu'_2, \dots$ olan matrislerin sayısıdır.
2. $\langle \xi^\lambda, \varepsilon\xi^{\mu'} \rangle \ne 0$ ise $\mu \trianglerighteq \lambda$ olur.
3. $\langle \xi^\lambda, \varepsilon\xi^{\lambda'} \rangle = 1$'dir. Demek ki $\xi^\lambda$ ile $\varepsilon\xi^{\lambda'}$'nın tam olarak bir ortak indirgenemez bileşeni vardır ve bu bileşen her birinde bir kez geçer.
:::

::: proof
1. $H = S_\lambda$ ve $K = S_{\mu'}$ alın ve $S$, $K \backslash S_n / H$'nin bir temsilciler kümesi olsun. $\psi = 1$ ve $\varphi = \operatorname{Res}_K\varepsilon$ ile @cor:mck-intertwining gereğince
$$ \langle \xi^\lambda, \varepsilon\xi^{\mu'} \rangle = \sum_{s \in S}\langle 1, \varepsilon \rangle_{K_s}, \qquad K_s = K \cap sHs^{-1} . $$
$\nu = \mu'$ ile @lem:symr-double-cosets gereğince $K_s$ her $s(R_i) \cap B_j$ kümesini olanaklı bütün yollarla permüte eder. Bu kümelerden birinin iki elemanı varsa $K_s$ bir transpozisyon içerir, dolayısıyla $\varepsilon$, $K_s$ üzerinde aşikâr değildir ve @thm:chor-orthogonality gereğince $\langle 1, \varepsilon \rangle_{K_s} = 0$ olur. Değilse $K_s = 1$'dir ve terim $1$'dir. Demek ki toplam, $A(s)$'nin $0$'lardan ve $1$'lerden oluşan bir matris olduğu çift yan kümeleri sayar. Lemmanın 1. maddesi gereğince bu, böyle matrislerin sayısıdır.
2. 1\. madde gereğince $0$'lardan ve $1$'lerden oluşan, satır ve sütun toplamları bunlar olan bir $A$ matrisi vardır. $A(s) = A$ olan bir $s$ alın. $t$, $\lambda$'nın, $i$ satırında $s(R_i)$'nin sayıları bulunan doldurması olsun. $\mu$'nün $j$ sütununda $\mu'_j = |B_j|$ kutu vardır, dolayısıyla $\mu$'nün, $j$ sütununda $B_j$'nin sayıları bulunan bir $u$ doldurması vardır. $A$'nın elemanları $0$ ve $1$ olduğundan, $t$'nin bir satırındaki iki sayı hiçbir zaman $u$'nun bir sütununda bulunmaz. @lem:symr-row-column gereğince $\mu \trianglerighteq \lambda$ olur.
3. $\mu = \lambda$ olsun. Diyagram böyle bir matris verir: $j \le \lambda_i$ ise $A_{ij} = 1$, değilse $0$. Tersine, böyle herhangi bir matris için @lem:symr-row-column lemmasının 2. maddesi yukarıdaki $t$ ve $u$ doldurmalarına uygulanır. Demek ki $t$'nin $i$ satırı tam olarak $u$'nun $1, \dots, \lambda_i$ sütunlarıyla kesişir ve $A$ diyagramdır. Demek ki sayı $1$'dir. Şimdi, toplamlar $\operatorname{Irr}(S_n)$ üzerinden olmak üzere, $\xi^\lambda = \sum_\chi m_\chi\chi$ ve $\varepsilon\xi^{\lambda'} = \sum_\chi n_\chi\chi$ yazın. O zaman bütün $m_\chi, n_\chi \ge 0$ tam sayı olmak üzere $\sum_\chi m_\chi n_\chi = 1$ olur. Demek ki tam olarak bir $\chi$ için $m_\chi n_\chi \ne 0$'dır ve onun için $m_\chi = n_\chi = 1$'dir.
:::

$\xi^\lambda$ ile $\varepsilon\xi^{\lambda'}$'nın ortak bileşenini $\chi^\lambda$ ile gösteririz. $\lambda = (2, 2)$ için $\lambda' = (2, 2)$'dir ve @sec:symr-young-modules kısmından $\xi^{(2, 2)} = 1 + \chi_3 + \chi_2$'dir. İşaretle çarpılmış hâli $\operatorname{sgn} + \chi_3' + \chi_2$'dir, dolayısıyla $\chi^{(2, 2)} = \chi_2$ olur.

::: theorem thm:symr-irreducibles ($S_n$'nin indirgenemez karakterleri) {lean="none: the proof needs the inner products of the Young permutation characters and the construction of the characters chi^lambda, which is long and left to a later pass"}
$n$'nin $\lambda$ bölüntüleri için $\chi^\lambda$ karakterleri birbirinden farklıdır ve bunlar $S_n$'nin bütün indirgenemez karakterleridir.
:::

::: proof
$\chi^\lambda = \chi^\mu$ olsun. Bu karakter hem $\xi^\lambda$'nın hem $\varepsilon\xi^{\mu'}$'nün bir bileşenidir, dolayısıyla $\langle \xi^\lambda, \varepsilon\xi^{\mu'} \rangle \ge 1$ olur. @thm:symr-unique-common gereğince $\mu \trianglerighteq \lambda$ olur. Aynı şekilde $\lambda \trianglerighteq \mu$, dolayısıyla $\lambda = \mu$ olur. Demek ki $p(n)$ farklı indirgenemez karakterimiz vardır. @prop:symr-class-count gereğince başka yoktur.
:::

## Eşlenik bölüntüler

Bölüntülerin eşleniğini almak, karakterleri işaretle çarpmaya karşılık gelir (@fig:symr-conjugate).

::: proposition prop:symr-conjugate (Aşikâr karakter, işaret, standart karakter ve eşlenik alma) {lean="none: the proof needs the inner products of the Young permutation characters and the construction of the characters chi^lambda, which is long and left to a later pass"}
$n \ge 2$ olsun ve $\pi$, $S_n$'nin $\{1, \dots, n\}$ üzerindeki permütasyon karakteri olsun.

1. $\chi^{(n)} = 1$ ve $\chi^{(1^n)} = \varepsilon$'dur.
2. $\chi^{(n - 1, 1)} = \pi - 1$'dir, yani standart temsilin karakteridir (@prop:rgal-sign-standard).
3. $n$'nin her $\lambda$ bölüntüsü için $\chi^{\lambda'} = \varepsilon\chi^\lambda$ olur.
:::

::: figure fig:symr-conjugate {fig=a8-symr-conjugate width=0.95}
$\lambda = (4, 2, 1)$'in diyagramı ve köşegene göre yansıması, yani $\lambda' = (3, 2, 1, 1)$'in diyagramı. Yansıma satırlarla sütunların yerlerini değiştirir; karakterlerde ise işaretle çarpar: $\chi^{\lambda'} = \varepsilon\chi^\lambda$. Köşegen üzerindeki kutular yerinde kalır.
:::

::: proof
1. $S_{(n)} = S_n$ olduğundan $\xi^{(n)} = 1$'dir ve tek bileşeni $1$'dir. $\chi^{(1^n)}$ karakteri $\varepsilon\xi^{(1^n)'} = \varepsilon\xi^{(n)} = \varepsilon$'un bir bileşenidir, dolayısıyla $\varepsilon$'dur.
2. @sec:symr-young-modules kısmı gereğince $\xi^{(n - 1, 1)} = \pi$'dir. $S_n$'nin $n$ nokta üzerindeki etkisi iki kat geçişlidir, dolayısıyla $\pi - 1$ indirgenemez olmak üzere $\pi = 1 + (\pi - 1)$ olur (@thm:indr-doubly-transitive). $\pi$'nin $\chi^{(n - 1, 1)}$ bileşeni, @thm:symr-irreducibles gereğince $\chi^{(n)} = 1$'den farklıdır, dolayısıyla $\pi - 1$'dir.
3. $\varepsilon^2 = 1$ ve $|\varepsilon| = 1$ olduğundan $\varepsilon$ ile çarpma iç çarpımları korur. İndirgenemez karakterleri indirgenemez karakterlere götürür. $\chi^{\lambda'}$ karakteri, $\xi^{\lambda'}$ ile $\varepsilon\xi^{\lambda''} = \varepsilon\xi^\lambda$'nın ortak bir bileşenidir. Demek ki $\varepsilon\chi^{\lambda'}$, $\varepsilon\xi^{\lambda'}$ ile $\xi^\lambda$'nın ortak bir bileşenidir. @thm:symr-unique-common gereğince bu, $\chi^\lambda$'dır ve $\chi^{\lambda'} = \varepsilon\chi^\lambda$ olur.
:::

Bu, @sec:symr-opening kısmındaki adları ispatlar. $S_4$ için $\chi^{(3, 1)} = \pi - 1 = \chi_3$ ve $\chi^{(2, 1, 1)} = \varepsilon\chi_3 = \chi_3'$ olur, geriye $\chi^{(2, 2)} = \chi_2$ kalır. $S_3$ için $\chi^{(2, 1)} = \pi - 1 = 2, 0, -1$'dir. $\lambda = \lambda'$ olduğunda 3. madde $\varepsilon\chi^\lambda = \chi^\lambda$ der, dolayısıyla $\chi^\lambda$ tek permütasyonlarda sıfırdır. $\chi_2 = \chi^{(2, 2)}$ karakteri bunu gösterir.

::: check chk:symr-characters
1. @thm:symr-unique-common ile $S_4$ için $\langle \xi^{(3, 1)}, \varepsilon\xi^{(2, 1, 1)} \rangle$ ve $\langle \xi^{(2, 2)}, \varepsilon\xi^{(3, 1)} \rangle$ değerlerini hesaplayın.
2. $S_5$'in hangi $\chi^\lambda$'ları bütün tek permütasyonlarda sıfırdır?
3. $\chi^{(2, 1^{n - 2})} = \varepsilon(\pi - 1)$ olduğunu gösterin.
:::
