---
title: "Frobenius-Wielandt teoremi"
source: content/A15-finite-group-theory/06-frobenius-groups/03-frbg-theorem.md
source_hash: "1a3efb66"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S_4$ içinde $H$, mertebesi 8 olan bir dihedral grup olsun. Bu bir Sylow 2-alt grubudur ve üç eşleniği vardır. Farklı iki eşlenik, birim elemandan ve iki ayrık transpozisyonun çarpımlarından oluşan $V_4$ grubunda kesişir. Demek ki $S_4$, tümleyeni $H$ olan bir Frobenius grubu değildir. Ama kesişimler keyfî değildir. Hepsi $H$'nin bir normal alt grubu olan $V_4$'ün içindedir. Yine de çekirdek gibi bir şey var mıdır?

## Teorem

::: theorem thm:frbg-frobenius-wielandt (Frobenius-Wielandt teoremi) {lean="none: the theorem of Frobenius on the kernel is not in Mathlib, and this is a generalization of it"}
$H$, sonlu bir $G$ grubunun bir has alt grubu ve $M$, $H$'nin bir normal alt grubu olsun. Şunu varsayın:
$$
H \cap gHg^{-1} \le M \quad \text{şunların her biri için: } g \in G \setminus H .
$$ {#eq:frbg-wielandt-condition}
O zaman $G$'nin, $G = NH$ ve $N \cap H = M$ olan tam olarak bir $N$ normal alt grubu vardır. Bu, şu kümedir:
$$
N = G \setminus \bigcup_{g \in G} g(H \setminus M)g^{-1} .
$$ {#eq:frbg-wielandt-kernel}
:::

Buna **Frobenius-Wielandt teoremi** (theorem of Frobenius and Wielandt) denir. $M = 1$ ve $H \ne 1$ için koşul, $G$'nin tümleyeni $H$ olan bir Frobenius grubu olduğunu söyler ve @thm:bpq-frobenius-kernel teoremini elde ederiz. $M = H$ için koşul boştur ve $N = G$'dir. İlginç durumlar bu ikisinin arasındadır. $G/N$ bölüm grubu $H/M$'ye izomorftur. Demek ki tek bir $H$ alt grubu üzerindeki bir koşul, bütün grubun bir bölüm grubunu verir.

*İspatın planı.* $H/M$'nin her $\psi$ indirgenemez karakterini $G$'nin bir $\theta_\psi$ indirgenemez karakterine genişletiriz. Bunun için $M$ üzerinde sıfır olan $\psi - \psi(1)1_H$ farkını indükler, sonra $\psi(1)$ sabitini ekleriz. @eq:frbg-wielandt-condition koşulu, indüklenmiş fonksiyonun hesabını kolaylaştırdığı için devreye girer. Bütün $\theta_\psi$'lerin ortak çekirdeği @eq:frbg-wielandt-kernel içindeki kümedir. $M = 1$ durumu A8'deki ispattır.

::: proof
$D = H \setminus M$, $n = |G : H|$ ve $S = G \setminus \bigcup_g gDg^{-1}$ alın. $M = H$ durumu da kapsanır ve orada $D$ boştur.

*Adım 1: $S$'nin büyüklüğü.* $M$ alt grubu $H$'de normaldir, dolayısıyla $h \in H$ için $hDh^{-1} = D$'dir. Demek ki $gDg^{-1}$ yalnızca $gH$ yan kümesine bağlıdır. $g \notin H$ olsun. O zaman $D \cap gDg^{-1}$, $H \cap gHg^{-1}$'in, dolayısıyla varsayım gereğince $M$'nin içindedir. Ama $D$, $M$'nin hiçbir elemanını içermez. Demek ki $D \cap gDg^{-1}$ boştur. Bu yüzden $H$'nin $n$ yan kümesi, her biri $|H| - |M|$ elemanlı $n$ ayrık küme verir. Böylece şunu elde ederiz:
$$
|S| = |G| - n(|H| - |M|) = n|M| .
$$ {#eq:frbg-wielandt-size}

*Adım 2: $S \cap H = M$.* Tanım gereği $S$, $D$'nin hiçbir elemanını içermez. $m \in M$ olsun ve $d \in D$ ile $m = gdg^{-1}$ olduğunu varsayın. $g \in H$ ise $m \in D$'dir ve bu yanlıştır. $g \notin H$ ise $d = g^{-1}mg$, $H \cap g^{-1}Hg$'nin içindedir. Bu grup varsayım gereğince $M$'nin içindedir, oysa $d \notin M$'dir; bu bir çelişkidir. Demek ki $M \subseteq S$'dir.

*Adım 3: $G$ üzerinde bir sınıf fonksiyonu.* $\psi$, $H$'nin çekirdeği $M$'yi içeren bir indirgenemez karakteri olsun. Bunlar $H/M$'nin indirgenemez karakterleridir. $H$ üzerindeki $\beta = \psi - \psi(1)1_H$ sınıf fonksiyonu $M$ üzerinde 0'dır. Şunu iddia ediyoruz:
$$
\operatorname{Ind}_H^G\beta = 0 \text{ şunun üzerinde: } S, \qquad \operatorname{Ind}_H^G\beta = \beta \text{ şunun üzerinde: } D .
$$
@def:indr-induced-character tanımındaki formülü kullanın. $g$'deki değer, $x \in G$ ve $x^{-1}gx \in H$ olan bütün $\beta(x^{-1}gx)$'lerin toplamının $|H|$'ye bölünmesiyle bulunur. Yalnızca $x^{-1}gx \in D$ olan terimler 0'dan farklıdır. $g \in S$ ise böyle bir $x$ yoktur. $g \in D$ ve $x^{-1}gx \in D$ ise $g \in D \cap xDx^{-1}$'dir ve Adım 1 gereğince $x \in H$'dir. $x \in H$ olan terimlerin hepsinin değeri $\beta(g)$'dir ve bunlardan $|H|$ tane vardır. Bu, iddiayı ispatlar.

Şimdi $\theta = \operatorname{Ind}_H^G\beta + \psi(1)1_G$ alın. @thm:indr-induced-character gereğince bu, $G$'nin iki karakterinin farkıdır. $S$ üzerinde $\psi(1)$ değerini alır ve $D$ üzerinde $\psi$'ye eşittir.

*Adım 4: $\theta$ bir indirgenemez karakterdir.* $M$ üzerinde $\psi$ karakteri sabittir ve değeri $\psi(1)$'dir. $H$'deki ortogonallik bağıntıları (@thm:chor-orthogonality) gereğince $|\psi|^2$'nin $D$ üzerindeki toplamı $|H| - |M|\psi(1)^2$'dir. $|\theta|^2$'nin $D$'nin her eşleniği üzerindeki toplamı aynı sayıdır. @eq:frbg-wielandt-size gereğince
$$
\sum_{g \in G} |\theta(g)|^2 = n|M|\psi(1)^2 + n(|H| - |M|\psi(1)^2) = n|H| = |G| .
$$
olur. Demek ki $\langle \theta, \theta \rangle_G = 1$'dir. Ayrıca $1 \in M \subseteq S$ olduğundan $\theta(1) = \psi(1) > 0$'dır. @prop:chor-virtual-irreducible gereğince $\theta$ bir indirgenemez karakterdir. Ona $\theta_\psi$ diyelim.

*Adım 5: ortak çekirdek.* $N$, bütün $\theta_\psi$'lerin çekirdeklerinin kesişimi olsun. Bu, $G$'nin bir normal alt grubudur (@prop:ctab-kernel). Her $\theta_\psi$'nin $S$ üzerindeki değeri $\theta_\psi(1)$'dir, dolayısıyla $S \subseteq N$'dir. Tersine, $g \notin S$ olsun. O zaman $g$, bir $d \in D$ ile eşleniktir. $d$'nin $H/M$'deki görüntüsü 1 değildir. Bütün $\psi$'ler için $\psi(d) = \psi(1)$ olsaydı $\psi(1)\psi(d)$'nin $H/M$'nin indirgenemez karakterleri üzerinden toplamı $|H/M|$ olurdu. @thm:ctab-column-orthogonality gereğince bu toplam 0'dır. Demek ki en az bir $\psi$ için $\theta_\psi(g) = \psi(d) \ne \psi(1)$'dir ve $g \notin N$'dir. Böylece $N = S$ olur.

*Adım 6: $N$'nin özellikleri.* Adım 2 gereğince $N \cap H = M$'dir. Demek ki $|NH| = |N||H|/|M| = n|H| = |G|$ ve $G = NH$'dir.

*Adım 7: teklik.* $K$, $G = KH$ ve $K \cap H = M$ olan bir normal alt grup olsun. O zaman $K \cap gDg^{-1} = g(K \cap D)g^{-1}$ her $g$ için boştur, dolayısıyla $K \subseteq S$'dir. $|K| = |G||M|/|H| = n|M| = |S|$ olduğundan $K = S = N$ elde ederiz.
:::

@fig:frbg-wielandt ispattaki kümeleri $S_4$ için gösterir.

::: figure fig:frbg-wielandt {fig=a15-frbg-wielandt width=0.8}
$S_4$'ün 24 elemanı. Çerçeve, mertebesi 8 olan $H$ dihedral grubunu içerir. Alt parçası $M = V_4$, üst parçası $H \setminus M$'dir. İlk üç satır $H \setminus M$'nin üç eşleniğidir. Boyalı hücreler bunların hiçbirinde değildir ve $N = A_4$ normal alt grubunu oluşturur.
:::

::: example ex:frbg-wielandt-s4 (Dört harf üzerindeki simetrik grup)
$G = S_4$, $H$ mertebesi 8 olan bir dihedral alt grup ve $M = V_4$ olsun. $H \setminus M$ kümesi iki transpozisyon ve iki 4-devir içerir. Bunun üç eşleniği, 6 transpozisyonu ve uzunluğu 4 olan 6 devri içerir. Geriye $|N| = 3 \cdot 4 = 12$ olan $N = A_4$ kalır. $H/M$ grubunun mertebesi 2'dir. $\psi$, onun 1'den farklı karakteri olsun. O zaman $\theta_\psi$, $A_4$ üzerinde 1, başka yerde $-1$'dir. Bu, işarettir.
:::

Bu örnekte $M$, $G$'de normaldir ve teorem, $G/M \cong S_3$ için Frobenius teoreminden fazlasını söylemez. Sonraki örnek farklıdır.

::: example ex:frbg-wielandt-eight (Dış parçalı bir basit grup)
$G$, $\mathbb{F}_8 \cup \{\infty\}$ projektif doğrusunun şu permütasyonlarının grubu olsun:
$$
x \mapsto \frac{a\sigma(x) + b}{c\sigma(x) + d}, \qquad a, b, c, d \in \mathbb{F}_8, \ ad - bc \ne 0, \ \sigma \in \operatorname{Aut}(\mathbb{F}_8)
$$
$\sigma$ otomorfizması $x \mapsto x$, $x \mapsto x^2$ ve $x \mapsto x^4$ dönüşümlerinden biridir, dolayısıyla mertebe $3 \cdot 504 = 1512$'dir. $H$, bir Sylow 3-alt grubunun normalleyeni olsun. Sayıları bir programdan alıyoruz. $H$'nin mertebesi 54'tür ve $H$'nin 28 eşleniği vardır. Öteki eşleniklerin her biri $H$ ile mertebesi 2 olan bir grupta kesişir. $M$, $H$'nin $\sigma = 1$ olan elemanlarının, mertebesi 18 olan alt grubu olsun. $H$'deki indeksi 3'tür, dolayısıyla $H$'nin mertebesi 2 olan bütün elemanlarını içerir. Teoremin koşulu geçerlidir. Demek ki $|N| = 28 \cdot 18 = 504$'tür ve $N$, $\sigma = 1$ olan dönüşümlerin grubudur. Burada $M$, $G$'de normal değildir. $N$'nin dışındaki $1008$ eleman, $H$'nin her eşleniği için bir tane olmak üzere, 36 elemanlı 28 kümeye ayrılır.
:::

## Karakter kullanmayan ispatlar

Teoremdeki $N$ kümesi karakterler olmadan tanımlanır. Yine de ispat, $N$'nin iki elemanının çarpımının $N$'nin içinde olduğunu doğrudan göstermez. A8, $M = 1$ için karakter kullanmayan bir ispatın bilinmediğini söyler. Biz de Aralık 2026'ya kadar kabul görmüş bir ispat bulmadık. Bölümün sonundaki notlar, böyle bir ispat verdiğini öne süren iki metni anar.

Özel durumlar için elemanter ispatlar vardır. $|H|$ çift sayı ise Burnside'ın kısa bir akıl yürütmesi yeter [@burnside1897, Kısım 105]. Her $x$ noktası için, $x$'i sabit bırakan ve mertebesi 2 olan bir $t_x$ elemanı seçin. $y \ne x$ olsun. $t_xt_y$, $z$'yi sabit bırakıyorsa $t_y(z)$'yi de sabit bırakır. $z$ ve $t_y(z)$ noktaları farklıdır, çünkü hiçbir noktayı hem $t_x$ hem de $t_y$ sabit bırakmaz. Demek ki $t_xt_y = 1$'dir, ama $t_x \ne t_y$'dir. Demek ki $t_xt_y$'nin sabit noktası yoktur. Bu yüzden sabit bir $x$ için $t_xt_y$ çarpımları $N$'nin $|N|$ elemanının hepsidir. $(t_xt_y)^{-1}(t_xt_z) = t_yt_z$ olduğundan $N$ kümesi bir alt gruptur.

::: check chk:frbg-theorem
1. $S_4$ içinde $H$, mertebesi 8 olan bir dihedral grup olsun. @eq:frbg-wielandt-condition koşulu $H$'nin hangi $M$ normal alt grupları için sağlanır?
2. $r$, $D_6$'da mertebesi 6 olan bir dönme, $s$ de bir yansıma olsun. Teoremi $H = \{1, r^3, s, r^3s\}$ ve $M = \{1, r^3\}$ için uygulayın. $N$ nedir?
3. İspat, $M$'nin $H$'de normal olduğunu nerede kullanır?
:::
