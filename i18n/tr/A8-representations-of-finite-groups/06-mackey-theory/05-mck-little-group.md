---
title: "Küçük gruplar yöntemi"
source: content/A8-representations-of-finite-groups/06-mackey-theory/05-mck-little-group.md
source_hash: "e5b63d86"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitabın birçok grubu, $A$ değişmeli olmak üzere $G = A \rtimes H$ biçiminde yarı direkt çarpımlardır: dihedral gruplar, $A_4$, $S_4$, $F_{20}$ ve afin gruplar. Bunlar için Clifford karşılık gelmesi eksiksiz bir reçeteye dönüşür. $A$'nın karakterleri doğrusaldır ve $H$ onları permüte eder. Her yörünge, sabitleyeninin indirgenemez karakterleriyle birlikte, $G$ için indirgenemez karakterler verir.

## Yöntem

$A$, $G$'nin değişmeli bir normal alt grubu ve $H$, $A \cap H = 1$ ve $AH = G$ olan bir alt grup olsun. A3, @thm:sdp-internal-semidirect gereğince $G \cong A \rtimes H$ olur ve her $g \in G$, tam olarak bir $a \in A$, $h \in H$ ikilisi için $ah$'dir. $\hat A = \operatorname{Irr}(A)$ olsun; bu, $|A|$ doğrusal karakterden oluşan bir kümedir (@thm:rgal-abelian-degree-one, @thm:chor-basis). $H$ grubu $\hat A$ üzerinde ${}^h\lambda(a) = \lambda(h^{-1}ah)$ ile etki eder; $A$ değişmeli olduğundan $A$'nın her elemanı her $\lambda$'yı sabit bırakır. Demek ki $I_G(\lambda) = AH_\lambda$ olur; burada $H_\lambda$, $\lambda$'nın $H$'deki sabitleyenidir.

::: theorem thm:mck-little-group (Küçük gruplar yöntemi) {lean="none: Mathlib has no Clifford theory, and the proof is left to a later pass"}
$A$ değişmeli olmak üzere $G = A \rtimes H$ olsun. $\lambda_1, \dots, \lambda_r$, $H$'nin $\hat A$ üzerindeki yörüngelerinin temsilcileri olsun. $H_i$, $\lambda_i$'nin $H$'deki sabitleyeni olsun ve $G_i = AH_i$ olsun.

1. $a \in A$ ve $h \in H_i$ için $\tilde\lambda_i(ah) = \lambda_i(a)$ fonksiyonu $G_i$'nin doğrusal bir karakteridir.
2. $\rho \in \operatorname{Irr}(H_i)$ için $G_i$ üzerinde $\tilde\rho(ah) = \rho(h)$ olsun. O zaman $\theta_{i, \rho} = \operatorname{Ind}_{G_i}^G(\tilde\lambda_i\tilde\rho)$ indirgenemezdir ve derecesi $[H : H_i]\rho(1)$'dir.
3. $G$'nin her indirgenemez karakteri, tam olarak bir $(i, \rho)$ ikilisi için $\theta_{i, \rho}$'dur.
:::

$H_i$ alt grupları küçük gruplardır, teorem de **küçük gruplar yöntemi**dir (little group method). Yöntem Wigner'e ve Mackey'ye dayanır [@serre1977, Kısım 8.2].

::: proof
Madde 1 için $a, a' \in A$ ve $h, h' \in H_i$ olsun. O zaman $(ah)(a'h') = a(ha'h^{-1}) \cdot hh'$ olur ve $h^{-1} \in H_i$ olduğundan $\lambda_i(ha'h^{-1}) = {}^{h^{-1}}\lambda_i(a') = \lambda_i(a')$'dür. Demek ki $\tilde\lambda_i$ çarpımsaldır. $\tilde\rho$ fonksiyonu, $\rho$'nun $G_i \to G_i/A \cong H_i$ boyunca yükseltmesidir, dolayısıyla @prop:ctab-lift gereğince indirgenemezdir.

Kısım 6.4'e göre $I_G(\lambda_i) = G_i$'dir. @prop:mck-clifford-correspondence gereğince $\rho \mapsto \tilde\lambda_i\tilde\rho$'nun $\operatorname{Irr}(H_i)$'den $\operatorname{Irr}(G_i \mid \lambda_i)$ üzerine birebir örten bir dönüşüm olduğunu göstermek yeterlidir. $|\tilde\lambda_i(g)| = 1$ olduğundan $\tilde\lambda_i\tilde\rho$'nun normu, $\tilde\rho$'nun $1$ olan normudur. Demek ki $\tilde\lambda_i\tilde\rho$ indirgenemezdir ve $A$'ya kısıtlaması $\rho(1)\lambda_i$'dir. $\tilde\lambda_i$ hiçbir yerde sıfır olmadığından dönüşüm birebirdir. $\eta \in \operatorname{Irr}(G_i \mid \lambda_i)$ olsun. $\lambda_i$ karakteri $G_i$ altında değişmezdir, dolayısıyla @thm:mck-clifford gereğince $\operatorname{Res}_A\eta = e\lambda_i$ olur. O zaman $\eta' = \eta\overline{\tilde\lambda_i}$ indirgenemezdir ve $a \in A$ için $\eta'(a) = e = \eta'(1)$ olur. Demek ki $A \subseteq \ker\eta'$'dür (@def:ctab-kernel) ve @prop:ctab-lift gereğince bir $\rho \in \operatorname{Irr}(H_i)$ için $\eta' = \tilde\rho$ olur. Demek ki $\eta = \tilde\lambda_i\tilde\rho$'dur.

Madde 3 için $\chi \in \operatorname{Irr}(G)$ olsun. Bir $\lambda \in \hat A$, $\operatorname{Res}_A\chi$'nin bir indirgenemez bileşenidir. @thm:mck-clifford gereğince indirgenemez bileşenler tek bir yörünge oluşturur, dolayısıyla $\chi$ tam olarak bir $\lambda_i$'nin üzerindedir. O zaman yukarıdaki birebir örten dönüşüm gereğince tam olarak bir $\rho$ için $\chi = \theta_{i, \rho}$ olur.
:::

Dereceler sayımı kontrol eder. $\lambda_i$'nin yörüngesinin $[H : H_i]$ elemanı vardır, dolayısıyla
$$ \sum_{i, \rho}\theta_{i, \rho}(1)^2 = \sum_i [H : H_i]^2\sum_{\rho}\rho(1)^2 = \sum_i [H : H_i]^2|H_i| = |H|\sum_i [H : H_i] = |H|\,|A|, $$
bu, @cor:chor-sum-squares sonucunun gerektirdiği gibi $|G|$'dir.

## Dört örnek

Dihedral gruplar. Burada $D_n = C_n \rtimes \langle s \rangle$'dir ve $s$, $\lambda_k$'yi $\lambda_{-k}$'ye gönderir (Kısım 6.3). $n$ tek sayı ise yörüngeler $\{\lambda_0\}$ ve $(n - 1)/2$ çifttir. Sabit kalan $\lambda_0$'ın küçük grubu $C_2$'dir ve bu $2$ doğrusal karakter verir; her çift ise derecesi $2$ olan bir karakter verir. $n$ çift sayı ise $\lambda_{n/2}$ de sabit kalır. Bu, $4$ doğrusal karakter ve derecesi $2$ olan $(n - 2)/2$ karakter verir. $n = 6$ için $4 + 2 \cdot 4 = 12$ olur.

$A_4 = V_4 \rtimes \langle (1\ 2\ 3) \rangle$ grubu. $\hat V_4$ üzerindeki yörüngeler $\{1\}$ ve $\{\mu_1, \mu_2, \mu_3\}$'tür (Kısım 6.4). Birincisinin küçük grubu, $3$ doğrusal karakteri olan $C_3$'tür ve bunlar $1, \lambda, \bar\lambda$'yı verir. İkincisinin küçük grubu $1$'dir ve derecesi $3$ olan $\operatorname{Ind}_{V_4}^{A_4}\mu_1 = \psi$'yi verir.

$S_3$, $4$ noktasının sabitleyeni olmak üzere $S_4 = V_4 \rtimes S_3$ grubu. $\{1\}$ yörüngesinin küçük grubu $S_3$'tür; $S_3$'ün $1$, $\operatorname{sgn}$ ve derecesi $2$ olan karakterleri $1$, $\operatorname{sgn}$ ve $\chi_2$'ye yükselir. $\{\mu_1, \mu_2, \mu_3\}$ yörüngesinin küçük grubunun mertebesi $2$'dir ve bunun iki karakteri, derecesi $3 \cdot 1 = 3$ olan iki karakteri, yani $\chi_3$ ve $\chi_3'$'yü verir. Dereceler $1, 1, 2, 3, 3$'tür; bu, Bölüm 4'ün tablosudur.

$C_4 = \{x \mapsto ax\}$ olmak üzere $F_{20} = T \rtimes C_4$ grubu. Kısım 6.3'teki gibi $x \mapsto ax$, $\theta_c(x \mapsto x + b) = \zeta^{cb}$ karakterini $\theta_{c/a}$'ya gönderir. $a = 2$ için bu, $c \mapsto 3c$, yani $1 \to 3 \to 4 \to 2 \to 1$ devridir (@fig:mck-little-group). $\{\theta_0\}$ yörüngesi $C_4$'ün $4$ doğrusal karakterini verir; öteki dört karakterin yörüngesinin küçük grubu ise $1$'dir. Bu yörünge derecesi $4$ olan bir karakter verir.

::: figure fig:mck-little-group {fig=a8-mck-little-group width=0.8}
$T \cong C_5$'in beş $\theta_c$ karakteri, birim çember üzerinde $\theta_c(x \mapsto x + 1) = \zeta^c$ değerlerine yerleştirilmiş. $F_{20}$'nin $x \mapsto 2x$ elemanı $\theta_c$'yi $\theta_{3c}$'ye gönderir ve oklar bu $4$-devri gösterir. Demek ki $C_4$'ün iki yörüngesi vardır: küçük grubu $C_4$ olan $\{\theta_0\}$ ve küçük grubu $1$ olan öteki dört karakter.
:::

## Sonlu bir cismin afin grubu

$F$, $q$ elemanlı sonlu bir cisim olsun. $\operatorname{Aff}(F)$ afin grubu, $F$'nin $a \ne 0$ olan $x \mapsto ax + b$ dönüşümlerinin grubudur ve mertebesi $q(q - 1)$'dir. Ötelemeler değişmeli bir $A \cong (F, +)$ normal alt grubu, $x \mapsto ax$ dönüşümleri ise bir $H \cong F^{\times}$ tümleyeni oluşturur.

::: proposition prop:mck-affine-group (Afin grup) {lean="none: the statement lists the irreducible characters of the affine group of a finite field, which needs the little group method and is left to a later pass"}
$q \ge 3$ olsun. $\operatorname{Aff}(F)$ grubunun, ötelemelerde $1$ olan $q - 1$ doğrusal karakteri ve derecesi $q - 1$ olan bir indirgenemez $\psi_{q-1}$ karakteri daha vardır. Bunun değeri $1$'de $q - 1$, $b \ne 0$ olan her $x \mapsto x + b$ ötelemesinde $-1$, $a \ne 1$ olan her dönüşümde $0$'dır.
:::

::: proof
$\tau$, $(F, +)$'nın $1$'den farklı bir doğrusal karakteri olsun. $|\hat A| = q \ge 2$ olduğundan böyle bir karakter vardır. $c \in F$ için $\tau_c(b) = \tau(cb)$ koyun. $c \ne c'$ iken $\tau_c = \tau_{c'}$ ise bütün $b$ için $\tau((c - c')b) = 1$ olur ve $(c - c')b$, $F$'nin tamamını tarar, dolayısıyla $\tau = 1$ olur. Bu yanlıştır. Demek ki $q$ tane $\tau_c$ karakteri birbirinden farklıdır ve $\hat A = \{\tau_c : c \in F\}$ olur.

$h$, $x \mapsto ax$, $t_b$ de $x \mapsto x + b$ dönüşümü olsun. O zaman $h^{-1}t_bh = t_{a^{-1}b}$, dolayısıyla ${}^h\tau_c = \tau_{c/a}$ olur. $H$'nin yörüngeleri, küçük grubu $H$ olan $\{\tau_0\}$ ile $c \ne 0$ olan $q - 1$ tane $\tau_c$ karakterinin, küçük grubu $1$ olan kümesidir. @thm:mck-little-group gereğince birinci yörünge, değişmeli $H$ grubunun, $G$'ye yükseltilmiş $q - 1$ doğrusal karakterini verir. İkincisi, derecesi $q - 1$ olan $\psi_{q-1} = \operatorname{Ind}_A^G\tau_1$'i verir.

Değerler için, $A$ normaldir, dolayısıyla @thm:indr-induced-character gereğince $A$'nın dışında $\psi_{q-1} = 0$'dır. $x \mapsto ax$ dönüşümleri $A$'nın yan kümelerinin temsilcileridir, dolayısıyla Kısım 6.2'nin yan küme biçimi $(\ast)$ gereğince
$$ \psi_{q-1}(t_b) = \sum_{a \ne 0}\tau(a^{-1}b) = \sum_{c \ne 0}\tau(c) = -1 \qquad (b \ne 0), $$
çünkü $\sum_{c \in F}\tau(c) = |F|\langle \tau, 1 \rangle = 0$'dır.
:::

$q = 5$ için bu, yine $F_{20}$'nin tablosudur. $q = 7$ için $\operatorname{Aff}(\mathbb{Z}/7)$'nin mertebesi $42$'dir; $6$ doğrusal karakteri ve derecesi $6$ olan bir karakteri vardır ve $6 \cdot 1 + 36 = 42$ olur. Grup $\mathbb{Z}/7$'nin $7$ noktası üzerinde etki eder (@fig:mck-affine). $0$'ın sabitleyeni $H$'dir ve $H$ öteki $6$ nokta üzerinde, $F^{\times}$'ın kendi üzerinde etki ettiği gibi, sabit nokta olmadan etki eder. Demek ki etki iki kat geçişlidir ve @thm:indr-doubly-transitive gereğince $\psi_6 = \pi - 1$ olur.

::: figure fig:mck-affine {fig=a8-mck-affine width=0.95}
$\mathbb{Z}/7$'nin afin grubunun $7$ nokta üzerindeki etkisi. Solda: $x \mapsto x + 1$ ötelemesi her noktayı tek bir $7$-devirle yerinden oynatır. Sağda: $x \mapsto 3x$ dönüşümü $0$'ı sabit bırakır ve $3$, $(\mathbb{Z}/7)^{\times}$'ı ürettiğinden öteki altı noktayı $1 \to 3 \to 2 \to 6 \to 4 \to 5 \to 1$ devriyle yerinden oynatır.
:::

::: check chk:mck-little-group
1. $D_4$'ün indirgenemez karakterlerinin derecelerini küçük gruplar yöntemiyle bulun.
2. $A$ değişmeli olmak üzere $G = A \times H$ bir direkt çarpım olsun. Yörüngeler ve küçük gruplar nelerdir?
3. $\operatorname{Aff}(F)$'nin kaç indirgenemez karakteri vardır? Sınıflarının sayısıyla karşılaştırın.
:::
