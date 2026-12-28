---
title: Bir oyundan ötekine
source: content/C9-cryptography/11-post-quantum/05-pqcs-fo.md
source_hash: "043c63d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birçok şifreleme şeması seçilmiş açık metinler altında güvenlidir ve seçilmiş şifreli metinler altında başarısız olur. ElGamal bunlardan biridir (@def:dlgc-elgamal): sayaç kipindeki gibi (@prop:symc-malleable), şifreli metindeki bir değişiklik mesajda planlı bir değişiklik verir. Anahtar değişimi için bir mekanizma, değiştirilmiş şifreli metinler gönderip cevabı izleyen bir saldırgana direnmelidir. Fujisaki ve Okamoto, yalnızca daha zayıf gücü olan bir şemaya bu gücü ekleyen bir dönüşüm verdi [@fujisakiokamoto2013]. Bu kısım onun bir biçimini, rastgele kâhin modelindeki ispatını ve durdurduğu saldırıyı verir.

## Dönüşüm

$\mathrm{PKE} = (\mathrm{Gen}, \mathrm{Enc}, \mathrm{Dec})$, mesaj kümesi $\mathcal{M}$ olan açık anahtarlı bir şifreleme şeması (@def:rsac-public-key-encryption) olsun. Rastgele seçimlerini görünür kılıyoruz: bunlar sonlu bir $\mathcal{R}$ kümesinden alınan $r$ rastgeleliğidir ve $\mathrm{Enc}(pk, m; r)$, $m$'nin $r$ rastgeleliğiyle elde edilen şifreli metnidir. $\mathrm{Dec}(sk, c)$ bir mesaj ya da $\bot$ döndürür. Şema ara sıra başarısız olabilir, bu yüzden bunun ne sıklıkta olduğunu ölçüyoruz. Bir anahtar çifti için şunu koyun:
$$ \delta(pk, sk) = \max_{m \in \mathcal{M}} \Pr_{r \leftarrow \mathcal{R}} \big[ \mathrm{Dec}(sk, \mathrm{Enc}(pk, m; r)) \ne m \big] , $$ {#eq:pqcs-failure}
ve şemanın $\delta$ başarısızlık olasılığı, $\delta(pk, sk)$'nin $\mathrm{Gen}$'den gelen anahtar çiftleri üzerinden ortalaması olsun. ElGamal gibi hiç başarısız olmayan bir şema için $\delta = 0$'dır.

::: definition def:pqcs-fo (Fujisaki ve Okamoto'nun dönüşümü)
$\mathrm{PKE}$ yukarıdaki gibi, $\mathcal{K}$ bir anahtar kümesi ve $\mathcal{S}$ sonlu bir küme olsun; $G \colon \mathcal{M} \to \mathcal{R}$, $H \colon \mathcal{M} \to \mathcal{K}$ ve $H' \colon \mathcal{S} \times \{0,1\}^* \to \mathcal{K}$ özet fonksiyonları olsun. $\mathrm{FO}[\mathrm{PKE}]$ anahtar kapsülleme mekanizmasının (@def:rsac-kem) üç algoritması vardır.

1. Anahtar üretimi: $(pk, sk) \leftarrow \mathrm{Gen}(1^\lambda)$ ve $s \leftarrow \mathcal{S}$. Açık anahtar $pk$, gizli anahtar $(sk, pk, s)$'dir.
2. Kapsülleme: $m \leftarrow \mathcal{M}$ çekin, $c = \mathrm{Enc}(pk, m; G(m))$ ve $K = H(m)$ hesaplayın ve $(c, K)$ döndürün.
3. $c$'nin kapsülünün açılması: $m' = \mathrm{Dec}(sk, c)$ hesaplayın. $m' \ne \bot$ ve $\mathrm{Enc}(pk, m'; G(m')) = c$ ise $H(m')$ döndürün. Aksi hâlde $H'(s, c)$ döndürün.

$\mathrm{PKE}$'den $\mathrm{FO}[\mathrm{PKE}]$'ye giden dönüşüme **Fujisaki-Okamoto dönüşümü** (Fujisaki-Okamoto transform) denir.
:::

Dönüşüm üç şey yapar. Rastgeleliği mesajdan türetir, böylece $m$ şifreli metnin tamamını belirler. Şifreyi çözerken yeniden şifreler, böylece yalnızca kendi mesajından dürüstçe yapılmış bir şifreli metin testi geçer. Ve söylemeden reddeder: testi geçemeyen bir şifreli metin, başka herhangi bir anahtar gibi görünen bir $H'(s, c)$ anahtarı alır. @fig:pqcs-fo iki algoritmayı gösterir.

::: figure fig:pqcs-fo {fig=c9-pqcs-fo width=1.0}
$\mathrm{FO}[\mathrm{PKE}]$ mekanizması. Solda: $r = G(m)$ rastgeleliği ve $K = H(m)$ anahtarı, ikisi de mesajdan gelir. Sağda: ikinci şifreleme (boyalı), çözülen $m'$ mesajından $c'$'yü kurar ve bir uyuşmazlık $H'(s, c)$ anahtarını verir. $\mathrm{Dec}$, $\bot$ döndürürse cevap yine $H'(s, c)$'dir.
:::

Bir mekanizma için seçilmiş şifreli metinli oyunda meydan okuyan bir anahtar çifti üretir ve kapsüllemeyle $(c^*, K_0)$'ı hesaplar. $K_1 \leftarrow \mathcal{K}$ ve $b \leftarrow \{0, 1\}$ çeker. Saldırgan $pk$, $c^*$ ve $K_b$'yi alır. Her $c \ne c^*$ için kapsülün açılmasını isteyebilir ve bir $b'$ biti döndürür. Avantajı, @def:symc-cca tanımındaki gibi, $\mathrm{Adv}^{\mathrm{cca}}(\mathcal{A}) = \lvert \Pr[b' = b] - \frac12 \rvert$'dir. Rastgele kâhin modelinde (@def:hmsg-random-oracle) $G$, $H$ ve $H'$ rastgele kâhinlerdir ve saldırgan onları sorgulayabilir.

::: theorem thm:pqcs-fujisaki-okamoto (Dönüşümün güvenliği)
$\mathrm{PKE}$'nin başarısızlık olasılığı $\delta$ olsun ve mesaj uzayı $\lvert \mathcal{M} \rvert \ge 2$ koşulunu sağlasın; $G$, $H$ ve $H'$ rastgele kâhinler olsun. $\mathcal{A}$, $\mathrm{FO}[\mathrm{PKE}]$'ye seçilmiş şifreli metinlerle karşı oynayan bir saldırgan olsun. $G$, $H$ ve $H'$'ye en çok $Q_G$, $Q_H$ ve $Q_{H'}$ sorgu, kapsül açma için de en çok $Q_D$ sorgu yapsın. $Q = Q_G + Q_H + Q_D + 1$ koyun. O zaman $\mathrm{PKE}$'ye seçilmiş açık metinlerle karşı oynayan (@def:rsac-pke-security) ve çalışma süresi $\mathcal{A}$'nınki artı $Q_H$ şifreleme ve tablolarının işi olan öyle bir $\mathcal{B}$ saldırganı vardır ki şu sağlanır:
$$ \mathrm{Adv}^{\mathrm{cca}}(\mathcal{A}) \le 2Q \, \mathrm{Adv}^{\mathrm{cpa}}(\mathcal{B}) + \frac{Q}{\lvert \mathcal{M} \rvert - 1} + 2Q\delta + \frac{Q_{H'}}{\lvert \mathcal{S} \rvert} . $$ {#eq:pqcs-fo-bound}
Öyleyse $\mathrm{PKE}$ seçilmiş açık metinler altında güvenli, $\delta$ ihmal edilebilir olsun ve $\lvert \mathcal{M} \rvert$ ile $\lvert \mathcal{S} \rvert$, $\lambda$ cinsinden her polinomdan daha hızlı büyüsün. O zaman $\mathrm{FO}[\mathrm{PKE}]$, rastgele kâhin modelinde seçilmiş şifreli metinler altında güvenlidir.
:::

::: proof
*Adım 1: mesajı bulmak.* Tek yönlülük oyununda meydan okuyan $(pk, sk)$'yi, bir $m^* \leftarrow \mathcal{M}$ mesajını ve $r^* \leftarrow \mathcal{R}$ rastgeleliğini çeker ve bir $\mathcal{B}_1$ saldırganına $pk$ ile $c^* = \mathrm{Enc}(pk, m^*; r^*)$'ı verir. Saldırgan $m^*$'ı döndürürse kazanır ve $\mathrm{Adv}^{\mathrm{ow}}(\mathcal{B}_1)$ kazanma olasılığıdır. Süresi yaklaşık aynı olan bir $\mathcal{B}$ için şunun geçerli olduğunu gösteriyoruz:
$$ \mathrm{Adv}^{\mathrm{ow}}(\mathcal{B}_1) \le 2 \, \mathrm{Adv}^{\mathrm{cpa}}(\mathcal{B}) + \frac{1}{\lvert \mathcal{M} \rvert - 1} . $$ {#eq:pqcs-ow-cpa}
$\mathcal{B}$ saldırganı düzgün dağılımla birbirinden farklı iki $m_0, m_1$ mesajı çeker, onları ikilisi olarak gönderir ve $c = \mathrm{Enc}(pk, m_b)$'yi alır. $\mathcal{B}_1$'i $(pk, c)$ üzerinde çalıştırır. Cevap $m_0$ ise 0, $m_1$ ise 1, aksi hâlde düzgün dağılımlı bir bit döndürür. $m_b$ mesajı $\mathcal{M}$'de düzgün dağılımlıdır, bu yüzden $\mathcal{B}_1$ tek yönlülük oyununu görür ve $m_b$'yi $\varepsilon = \mathrm{Adv}^{\mathrm{ow}}(\mathcal{B}_1)$ olasılıkla döndürür. $m_b$ verildiğinde $m_{1-b}$ mesajı, diğer $\lvert \mathcal{M} \rvert - 1$ mesaj arasında düzgün dağılımlıdır ve $\mathcal{B}_1$'in gördüklerinden bağımsızdır. Demek ki $\mathcal{B}_1$ onu $\eta \le 1/(\lvert \mathcal{M} \rvert - 1)$ olasılıkla döndürür. O zaman $\Pr[b' = b] = \varepsilon + \frac12 (1 - \varepsilon - \eta)$, yani $\Pr[b' = b] - \frac12 = \frac12(\varepsilon - \eta)$ olur ve @eq:pqcs-ow-cpa buradan çıkar.

*Adım 2: her seferinde bir anahtar çifti.* $\mathrm{PKE}_1(m) = \mathrm{Enc}(pk, m; G(m))$ yazın. Bir $(pk, sk)$ anahtar çiftini sabitleyin, $\delta_0 = \delta(pk, sk)$ koyun ve Adım 3-8'deki bütün olasılıklar bu çifte göre koşullu olsun. Anahtar çiftine bağlı olmayan, tek yönlülük oyunundaki bir $\mathcal{B}_1$ saldırganı için şunu gösteriyoruz:
$$ \Big\lvert \Pr[b' = b] - \tfrac12 \Big\rvert \le \frac{Q_{H'}}{\lvert \mathcal{S} \rvert} + 2Q\delta_0 + Q \Pr[\mathcal{B}_1 \text{ kazanır}] $$ {#eq:pqcs-fo-one-key}
$\delta_0 = 1$ ise sağ taraf en az $2 > \frac12$'dir ve ispatlanacak bir şey yoktur. Öyleyse $\delta_0 < 1$ olsun. O zaman her $m$ için, $\mathrm{Dec}(sk, \mathrm{Enc}(pk, m; r)) = m$ olan $r$'lerin $\mathrm{Good}(m)$ kümesi boş değildir. @eq:pqcs-fo-one-key sınırının anahtar çiftleri üzerinden ortalaması, @eq:pqcs-ow-cpa ile birlikte, @eq:pqcs-fo-bound sınırını verir.

*Adım 3: gizli $s$ değeri.* $\mathsf{G}_0$ oyunu teoremin oyunudur. $\mathsf{G}_1$'de kapsül açma, $F$ yeni bir rastgele fonksiyon olmak üzere, $H'(s, c)$ yerine $F(c)$ döndürür. $\mathsf{G}_0$'da $H'(s, c) = F(c)$ olmak üzere iki oyun aynı rastgele seçimleri kullansın. O zaman iki oyun yalnızca, $\mathcal{A}$'nın $H'$'ye sorduğu $(s, c)$ noktalarının cevaplarında farklıdır. $\mathsf{G}_1$'de $\mathcal{A}$'nın gördüğü hiçbir şey $s$'ye bağlı değildir, bu yüzden $H'$'ye her sorgu $s$'ye $1/\lvert \mathcal{S} \rvert$ olasılıkla isabet eder. @lem:secd-difference gereğince $\mathsf{G}_0$ ve $\mathsf{G}_1$'deki $b' = b$ olasılıkları en çok $Q_{H'}/\lvert \mathcal{S} \rvert$ kadar farklıdır.

*Adım 4: yalnızca iyi rastgelelik.* $\mathsf{G}_2$'de $G$ kâhininin yerini, şöyle tanımlanan $G'$ alır. Her yeni $m$ noktası için $r \leftarrow \mathcal{R}$ çekin ve $G(m) = r$ olsun. $r \in \mathrm{Good}(m)$ ise $G'(m) = r$, aksi hâlde $G'(m)$, $\mathrm{Good}(m)$'nin düzgün dağılımlı bir elemanı olsun. $G$'nin değerinin hesaplandığı bir $m$ noktası $\mathrm{Good}(m)$ dışında bir rastgelelik almadıkça iki oyun uyuşur. Her yeni nokta için bunun olasılığı en çok $\delta_0$'dır, çünkü noktanın rastgeleliği, nokta seçildikten sonra çekilir. $\mathsf{G}_1$'de $G$ kâhini $m^*$'da, $\mathcal{A}$'nın sorgularında ve her kapsül açmada bir kez, yani en çok $Q_G + Q_D + 1 \le Q$ noktada hesaplanır. Maliyet en çok $Q\delta_0$'dır.

*Adım 5: $sk$ olmadan kapsül açma.* $G'$ altında $\mathrm{PKE}_1$ dönüşümü birebirdir, çünkü her $m$ için $\mathrm{Dec}(sk, \mathrm{PKE}_1(m)) = m$'dir. Bir $c$ şifreli metni ancak ve ancak bir $m$ için $c = \mathrm{PKE}_1(m)$ ise testi geçer ve o zaman $m' = m$'dir. Demek ki $\mathsf{G}_2$'de $c$'nin kapsülünün açılması, $c = \mathrm{PKE}_1(m)$ ise $H(m)$, $c$ görüntüde değilse $F(c)$'dir. $\mathsf{G}_3$ oyunu, $H$ ve $F$ yerine şifreli metinler üzerinde tek bir $L$ rastgele fonksiyonu kullanır. $H(m) = L(\mathrm{PKE}_1(m))$ cevabını verir, her $c \ne c^*$'ın kapsülünün açılması $L(c)$'dir ve $K_0 = L(c^*)$'dır. $\mathrm{PKE}_1$ birebir olduğundan $m \mapsto L(\mathrm{PKE}_1(m))$, $\mathcal{M}$ üzerinde rastgele bir fonksiyondur ve görüntünün dışındaki $L$, ondan bağımsız ikinci bir rastgele fonksiyondur. Demek ki $\mathsf{G}_2$ ve $\mathsf{G}_3$, $\mathcal{A}$'nın gördüğü her şeye aynı dağılımı verir ve $\Pr[b' = b]$ değişmez. $\mathsf{G}_3$ oyunu $sk$'yi kullanmaz.

*Adım 6: anahtar oyundan düşer.* $\mathsf{G}_3$'te $L(c^*)$ değeri $\mathcal{A}$'ya yalnızca $K_0$ olarak ve bir $H(m^*)$ sorgusunun cevabı olarak ulaşır. Nedeni şudur: $c^*$'ın kapsülünün açılmasına izin verilmez ve $\mathrm{PKE}_1(m) = c^*$ yalnızca $m = m^*$ için olur. $\mathsf{G}_4$'te $H(m^*)$ sorgusu düzgün dağılımlı yeni bir değer alır ve diğer her şey aynı kalır. Oyunlar yalnızca, $\mathcal{A}$'nın $H$'ye $m^*$'ı sorması olan $E$ olayında farklıdır. $\mathsf{G}_4$'te $L(c^*)$ değeri yalnızca $K_0$ için kullanılır, bu yüzden $K_0$, $K_1$ gibi, düzgün dağılımlıdır ve $\mathcal{A}$'nın gördüğü diğer her şeyden bağımsızdır. Demek ki $\mathsf{G}_4$'te $\Pr[b' = b] = \frac12$'dir ve @lem:secd-difference, $\lvert \Pr_3[b' = b] - \frac12 \rvert \le \Pr_4[E]$ verir. Aynı nedenle $\mathsf{G}_4$'ün, $K_0$'ı $L$'den bağımsız, düzgün dağılımlı yeni bir anahtar olarak çekmesini sağlayabiliriz. Bu, ne $\mathcal{A}$'nın gördüklerinin dağılımını ne de $\Pr_4[E]$'yi değiştirir.

*Adım 7: gerçek rastgeleliğe dönüş.* $\mathsf{G}_5$ oyunu, $G'$ yerine $G$ konmuş $\mathsf{G}_4$'tür. Şimdi $G$, $m^*$'da, $\mathcal{A}$'nın $G$'ye sorgularında ve $H$'ye her sorguda, yani en çok $Q$ noktada hesaplanır. Adım 4'teki gibi $\Pr_4[E] \le \Pr_5[E] + Q\delta_0$'dır.

*Adım 8: indirgeme.* $\mathcal{B}_1$ saldırganı $pk$'yi ve $c^* = \mathrm{Enc}(pk, m^*; r^*)$'ı alır. $K \leftarrow \mathcal{K}$ çeker ve $\mathcal{A}$'yı $(pk, c^*, K)$ üzerinde çalıştırır. $G$, $H'$ ve $L$'yi tablolarla, $H(m)$'yi $L(\mathrm{Enc}(pk, m; G(m)))$ ile, $c \ne c^*$'ın kapsülünün her açılmasını $L(c)$ ile cevaplar. Sonunda, $\mathcal{A}$'nın $G$'ye ya da $H$'ye gönderdiği mesajların listesinden düzgün dağılımla bir eleman döndürür. $E^*$, $\mathcal{A}$'nın $G$'ye ya da $H$'ye $m^*$'ı göndermesi olayı olsun, yani $E \subseteq E^*$. $E^*$ gerçekleşene kadar $\mathcal{A}$'nın gördüklerinin dağılımı burada $\mathsf{G}_5$'teki ile aynıdır. Orada $G(m^*)$ düzgün dağılımlıdır ve, buradaki $r^*$ gibi, yalnızca $c^*$'da görünür; iki çalıştırmada da $\mathcal{A}$'nın aldığı anahtar düzgün dağılımlıdır ve $L$'den bağımsızdır. Demek ki $E^*$'ın olasılığı iki çalıştırmada aynıdır. Listenin en çok $Q_G + Q_H \le Q$ elemanı vardır, bu yüzden $\Pr[\mathcal{B}_1 \text{ kazanır}] \ge \Pr_5[E^*]/Q \ge \Pr_5[E]/Q$ olur. Adım 3-8'in maliyetleri toplanınca @eq:pqcs-fo-one-key çıkar.
:::

@eq:pqcs-fo-bound sınırının her terimi bir adımın bedelidir. Birinci terimin önündeki $2Q$ çarpanı, Adım 8'deki tahminin ve Adım 1'in bedelidir. $Q/(\lvert \mathcal{M} \rvert - 1)$ terimi, mesaj kümesinin neden büyük olması gerektiğini gösterir. Az sayıda mesajla bir saldırgan hepsini deneyerek $m^*$'ı bulabilirdi. $2Q\delta$ terimi, bir kâhine her sorgunun, rastgeleliği şemayı başarısız kılan bir mesaj bulmak için bir şans olduğunu söyler, bu yüzden $\delta$, $1/Q$'nun çok altında olmalıdır. Son terim, retleri gizleyen $s$ sırrının bedelidir.

$H'(s, c)$ cevabı Adım 5'te önemlidir. Orada her şifreli metin $L(c)$ cevabını alır ve simülasyonun hangi şifreli metinlerin geçerli olduğunu bilmesi gerekmez. Açık bir $\bot$, saldırgana hangilerinin testi geçemediğini söylerdi ve o biçim için bilinen ispatlar şifreleme şemasından daha fazlasını ister [@hhk2017]. Yukarıdaki ispat, Hofheinz, Hövelmanns ve Kiltz'in modüler ispatının iki adımını tek bir oyun zincirinde birleştirir.

FIPS 203 mekanizmasını, dönüşümün bir varyantıyla bir şifreleme şemasından kurar ve NIST onun “IND-CCA2 güvenliği denen özelliği sağladığına inanıldığını” yazar [@fips203]. Bu varyantta hem anahtarı hem rastgeleliği tek bir özet fonksiyonu verir: $ek$ açık anahtar olmak üzere $(K, r) = G(m \,\|\, H(ek))$. Kapsül açma şifreyi çözer, $G(m' \,\|\, H(ek))$'den gelen rastgelelikle yeniden şifreler ve bir uyuşmazlıkta, 32 baytlık gizli bir $z$ için $J(z \,\|\, c)$ döndürür. Standart, karşılaştırmanın sonucunun gizli kalmasını ve hiçbir biçimde döndürülmemesini ister.

## İkinci şifreleme olmadan

@def:pqcs-fo tanımının 3. adımındaki kontrol bir ayrıntı değildir. $\mathrm{FO}^-[\mathrm{PKE}]$, onsuz mekanizma olsun: kapsül açma her $c$ için $H(\mathrm{Dec}(sk, c))$ döndürür. ElGamal için bu her şeyi kaybettirir.

::: proposition prop:pqcs-reaction-attack (Kontrolsüz mekanizmaya bir saldırı)
$\mathrm{PKE}$, üreteci $g$ ve açık anahtarı $h = g^a$ olan, asal $q$ mertebeli bir $\mathbb{G}$ grubundaki ElGamal (@def:dlgc-elgamal) olsun. $c^* = (u, v)$, $\mathrm{FO}^-[\mathrm{PKE}]$'nin meydan okuması olsun ve $c' = (ug, vh)$ koyun. O zaman $c' \ne c^*$'dır ve $c'$, $c^*$'ın $m^*$ mesajına çözülür. Demek ki kapsül açma kâhini $c'$'ye $H(m^*) = K_0$ cevabını verir. $c'$'yü soran ve ancak ve ancak cevap $K_b$'ye eşitse 0 döndüren saldırganın avantajı $\frac12 - 1/(2\lvert \mathcal{K} \rvert)$'dir. $\mathrm{FO}[\mathrm{PKE}]$'de aynı sorgu $H'(s, c')$ cevabını alır.
:::

İspat @exr:pqcs-reaction-attack alıştırmasıdır. Kâhin saldırgana gerçek $K_0$ anahtarını söyler, bu yüzden saldırgan $b$ bitini ve tarafların kullanacağı anahtarı öğrenir. $a$'yı ya da $m^*$'ı öğrenmez. $c'$ ikilisi, $m^*$'ın $r + 1$ rastgeleliğiyle elde edilen dürüst şifreli metnidir ve kontrol, bunun $G(m^*)$ rastgeleliği olmadığını bulur.

::: example ex:pqcs-reaction-toy (Örnek grupta saldırı)
Bölüm 6'nın grubunu alın: $p = 2039$, mertebesi 1019 olan $g = 4$ üreteci, $a = 123$ gizli anahtarı ve $h = 4^{123} \bmod 2039 = 572$ açık anahtarı. Mesaj $m^* = 530$ olsun ve kâhin $G(530) = 456$ rastgeleliğini versin. O zaman $c^* = (4^{456}, 530 \cdot 572^{456}) = (1777, 930)$ olur. Saldırgan, iki çarpım da 2039 modülünde olmak üzere, $c' = (1777 \cdot 4, 930 \cdot 572) = (991, 1820)$ gönderir. Şifre çözme $1820 \cdot 991^{-123} \equiv 530 \pmod{2039}$ verir. Kontrol olmadan cevap $H(530) = K_0$'dır. Kontrolle, kapsül açma $\mathrm{Enc}(pk, 530; 456) = (1777, 930) \ne (991, 1820)$ hesaplar ve $K_0$ hakkında hiçbir şey söylemeyen $H'(s, (991, 1820))$'yi döndürür.
:::

Buradaki grubun 1019 mesajı vardır; bu, @thm:pqcs-fujisaki-okamoto için çok azdır. Örnek yalnızca kontrolün engellediği adımı gösterir. İkinci bir tehlike, ara sıra başarısız olan şemalardan gelir. Şifre çözme başarısız olduğunda alıcı görünür biçimde tepki verirse her cevap, @sec:symc-cca kısmındaki dolgu kâhininde olduğu gibi, bir bitlik bilgidir. Bir şifre çözmenin başarısız olup olmadığı gizli anahtara bağlıdır, bu yüzden bu bitler anahtar hakkındadır. $H'(s, c)$ cevabı böyle bir bit vermez.

::: check chk:pqcs-fo
1. @eq:pqcs-fo-bound sınırının hangi terimi şema başarısız olabildiği için, hangisi mesaj kümesi küçük olabildiği için vardır?
2. @ex:pqcs-reaction-toy içinde saldırgan bunun yerine $(1777 \cdot 4^2, 930 \cdot 572^2)$ gönderiyor. Bu hangi mesaja çözülür ve $\mathrm{FO}[\mathrm{PKE}]$'nin kapsül açması ne döndürür?
3. $\lvert \mathcal{M} \rvert = 2^{256}$ ve $Q = 2^{64}$ olsun. $Q/(\lvert \mathcal{M} \rvert - 1)$ terimi yaklaşık ne kadar büyüktür?
:::
