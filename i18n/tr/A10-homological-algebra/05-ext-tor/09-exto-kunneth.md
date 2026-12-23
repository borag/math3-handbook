---
title: "Evrensel katsayılar ve Künneth"
source: content/A10-homological-algebra/05-ext-tor/09-exto-kunneth.md
source_hash: "a2c7d44a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir tensör çarpımının kohomolojisi

$R$ bir esas ideal bölgesi, $C$ ve $D$ de $R$-modüllerinin kompleksleri olsun. $H(C)$ ve $H(D)$, $H(C \otimes_R D)$'yi belirler mi? $R$ bir cisimse $H^n(C \otimes D) \cong \bigoplus_{p+q=n} H^p(C) \otimes H^q(D)$'dir. Genel olarak Tor ikinci bir terim verir ve daha fazlasını vermez, çünkü $i \geq 2$ için $\operatorname{Tor}_i$, $0$'dır.

::: theorem thm:exto-kunneth (Kompleksler için Künneth teoremi) {lean="none: the statement uses the tensor product of complexes, which Mathlib does not have"}
$C$, bir $R$ esas ideal bölgesi üzerinde düz modüllerin bir kompleksi, $D$ de $R$-modüllerinin bir kompleksi olsun. Her $n$ için şu doğal tam dizi vardır:
$$ 0 \to \bigoplus_{p+q=n} H^p(C) \otimes_R H^q(D) \to H^n(C \otimes_R D) \to \bigoplus_{p+q=n+1} \operatorname{Tor}_1^R(H^p(C), H^q(D)) \to 0 . $$ {#eq:exto-kunneth}
Bütün $C^p$ ve $D^q$ modülleri projektif olduğunda bu dizi parçalanır. Bu, **kompleksler için Künneth teoremi**dir (Künneth theorem for complexes).
:::

::: proof
$Z^p \subseteq C^p$ koçevrimler, $B^p$ de kosınırlar olsun. $R$ üzerindeki düz modüllerin alt modülleri burulmasızdır, dolayısıyla düzdür (@thm:injf-flat-torsion-free). $Z$ ve $B$, bu modüllerden oluşan ve diferansiyelleri sıfır olan kompleksler olsun. $B[1]$ üzerinde $0$ olan $d$'nin işareti farkıyla, $C$'nin diferansiyeli komplekslerin şu tam dizisini verir:
$$ 0 \to Z \to C \xrightarrow{\ d\ } B[1] \to 0 . $$ {#eq:exto-zb}
$B^{p+1}$ modülleri düzdür, dolayısıyla dizi $- \otimes_R D$'den sonra tam kalır. $Z^p$ modülleri düzdür ve $Z$'nin diferansiyelleri sıfırdır, dolayısıyla $H^n(Z \otimes_R D) = \bigoplus_{p+q=n} Z^p \otimes_R H^q(D)$'dir ve aynı biçimde $H^n(B[1] \otimes_R D) = \bigoplus_{p+q=n+1} B^p \otimes_R H^q(D)$'dir.

$H^n(B[1] \otimes_R D) \to H^{n+1}(Z \otimes_R D)$ bağlantı dönüşümünü $B^p \to Z^p$ içermeleri indükler. Gerçekten de $b = dc \in B^p$ olsun ve $z \in D^q$ bir koçevrim olsun. O zaman $c \otimes z$, $b \otimes z$'yi kaldırır ve $d(c \otimes z) = dc \otimes z = b \otimes z$'dir.

$0 \to B^p \to Z^p \to H^p(C) \to 0$ dizisi $H^p(C)$'nin bir düz çözülümüdür. Demek ki $B^p \otimes_R H^q(D) \to Z^p \otimes_R H^q(D)$'nin koçekirdeği $H^p(C) \otimes_R H^q(D)$, çekirdeği ise $\operatorname{Tor}_1^R(H^p(C), H^q(D))$'dir (@thm:exto-tor-balance). Uzun tam dizi, $H^n(C \otimes_R D)$'nin, $n$ derecesindeki bağlantı dönüşümünün çekirdeğinin $n - 1$ derecesindekinin koçekirdeği ile bir genişlemesi olduğunu söyler. Bu, @eq:exto-kunneth dizisidir. Bütün adımlar $C$ ve $D$'de doğaldır.

*Parçalanma.* Bütün $C^p$'ler projektif olsun. O zaman $B^{p+1}$ projektiftir (@cor:exto-pid), dolayısıyla bir $L^p$ alt modülü için $C^p = Z^p \oplus L^p$'dir. $\rho\colon C \to H(C)$'yi, $Z^p$'ye izdüşüm ve ardından $Z^p \to H^p(C)$ olarak tanımlayın; burada $H(C)$'nin diferansiyelleri sıfırdır. O zaman $\rho d = 0$'dır, dolayısıyla $\rho$ komplekslerin bir morfizmasıdır ve kohomoloji üzerinde birim dönüşümü indükler. $\rho'\colon D \to H(D)$'yi aynı biçimde alın. O zaman $\rho \otimes \rho'$, birinci dönüşümü parçalayan bir $H^n(C \otimes_R D) \to \bigoplus H^p(C) \otimes_R H^q(D)$ dönüşümü indükler.
:::

Homoloji indisleriyle $H_n(C \otimes_R D)$'nin Tor teriminde $p + q = n - 1$'dir (@fig:exto-kunneth).

::: figure fig:exto-kunneth {fig=a10-exto-kunneth width=0.95}
$C = D$ projektif düzlemin kompleksi iken, homoloji için Künneth teoremindeki iki toplam. $(p, q)$'daki bir nokta $H_p$ ve $H_q$'nun tensör çarpımıdır ve $n = p + q$ için sayılır. Renkli bir halka bunların $\operatorname{Tor}_1$'idir ve $n = p + q + 1$ için sayılır.
:::

::: example ex:exto-projective-planes (İki projektif düzlem)
$C$, $2, 1, 0$ homoloji derecelerindeki $\mathbb{Z} \xrightarrow{2} \mathbb{Z} \xrightarrow{0} \mathbb{Z}$ kompleksi olsun. Bu, gerçek projektif düzlemin homolojisini hesaplar: $H_0 = \mathbb{Z}$, $H_1 = \mathbb{Z}/2$ ve $H_2 = 0$. @fig:exto-kunneth içindeki resimde şunu okuruz:
$$ H_0(C \otimes C) = \mathbb{Z}, \quad H_1 = (\mathbb{Z}/2)^2, \quad H_2 = \mathbb{Z}/2, \quad H_3 = \operatorname{Tor}_1(\mathbb{Z}/2, \mathbb{Z}/2) = \mathbb{Z}/2, \quad H_4 = 0 . $$
$H(C)$'nin kendisiyle tensör çarpımı $H_3$'ü görmez.
:::

## Evrensel katsayılar

::: theorem thm:exto-universal-coefficients (Evrensel katsayılar) {lean="none: the statement uses the tensor product of complexes, which Mathlib does not have"}
$R$ bir esas ideal bölgesi, $M$ bir $R$-modülü ve $C$ projektif $R$-modüllerinin bir kompleksi olsun. Her $n$ için, $C$ ve $M$'de doğal olan şu tam diziler vardır:
$$ 0 \to H_n(C) \otimes_R M \to H_n(C \otimes_R M) \to \operatorname{Tor}_1^R(H_{n-1}(C), M) \to 0 , $$ {#eq:exto-uct-homology}
$$ 0 \to \operatorname{Ext}_R^1(H_{n-1}(C), M) \to H^n(\operatorname{Hom}^\bullet(C, M)) \to \operatorname{Hom}_R(H_n(C), M) \to 0 . $$ {#eq:exto-uct-cohomology}
İkisi de parçalanır. Bu, **kompleksler için evrensel katsayı teoremi**dir (universal coefficient theorem for complexes).
:::

::: proof
Birinci dizi, $0$ derecesindeki $D = M$ için @eq:exto-kunneth dizisidir. Bir önceki ispattaki $\rho \otimes 1$ dönüşümü onu, $M$ projektif olmadığında da parçalar.

İkincisi için, $n$ homoloji derecesindeki modüller, çevrimler ve sınırlar için $C_n$, $Z_n$ ve $B_n$ yazın. Hepsi projektiftir, dolayısıyla @eq:exto-zb her derecede parçalanır. $\operatorname{Hom}(-, M)$ funktörü, terimleri
$$ 0 \to \operatorname{Hom}(B_{n-1}, M) \to \operatorname{Hom}(C_n, M) \to \operatorname{Hom}(Z_n, M) \to 0 , $$
olan bir kompleksler tam dizisi verir ve dıştaki komplekslerin diferansiyelleri sıfırdır. İşaret farkıyla, $\operatorname{Hom}(Z_n, M) \to \operatorname{Hom}(B_n, M)$ bağlantı dönüşümü kısıtlamadır: $f\colon Z_n \to M$'yi $C_n$'ye genişletin ve $d$ ile bileşkesini alın. $0 \to B_n \to Z_n \to H_n(C) \to 0$ projektif çözülümü gereğince çekirdeği $\operatorname{Hom}(H_n(C), M)$, koçekirdeği $\operatorname{Ext}_R^1(H_n(C), M)$'dir. Uzun tam dizi @eq:exto-uct-cohomology dizisini verir. $\rho$ ile bileşke, $\operatorname{Hom}(H_n(C), M)$'yi $H^n(\operatorname{Hom}^\bullet(C, M))$'deki sınıflara gönderir ve ikinci dönüşümü parçalar.
:::

$M = \mathbb{Z}/m$ ve $R = \mathbb{Z}$ için @eq:exto-uct-homology dizisi, @sec:lexh-bockstein kısmındaki @eq:lexh-bockstein dizisidir. Teorem buna, dizinin parçalandığını ekler.

::: example ex:exto-not-natural (Parçalanmalar doğal değildir)
$C$, $1$ ve $0$ homoloji derecelerindeki $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ kompleksi, $C'$ de $1$ derecesindeki $\mathbb{Z}$ olsun. $1$ derecesindeki birim dönüşüm bir $f\colon C \to C'$ morfizmasıdır. $H_1(C) = 0$ ve $H_0(C') = 0$'dır, dolayısıyla $f$ homoloji üzerinde $0$'dır. Ama $H_1(C \otimes \mathbb{Z}/2) \to H_1(C' \otimes \mathbb{Z}/2)$, $\mathbb{Z}/2$'nin birim dönüşümüdür. Doğal bir parçalanma olsaydı $f \otimes \mathbb{Z}/2$, iki toplam terimi üzerinde, $f$'nin homoloji üzerinde indüklediği dönüşümlerle etki ederdi ve dolayısıyla $0$ olurdu.
:::

Demek ki $C$'nin homoloji grupları katsayılı grupları belirler, ama homoloji üzerindeki dönüşümler katsayılı dönüşümleri belirlemez.

::: check chk:exto-kunneth
1. $C$ projektif düzlemin kompleksi olsun. Bütün $n$ için $H_n(C \otimes \mathbb{Z}/2)$ ve $H^n(\operatorname{Hom}^\bullet(C, \mathbb{Z}))$'yi bulun.
2. $C$ ve $D$, her biri bir tek derecede olan $H(C) = \mathbb{Z}/3$ ve $H(D) = \mathbb{Z}/5$ ile, serbest Abel gruplarının kompleksleri olsun. $H(C \otimes D)$'yi bulun.
3. İspat, $R$'nin bir esas ideal bölgesi olduğunu nerede kullanır?
:::
