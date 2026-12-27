---
title: Mükemmel gizlilik
source: content/C9-cryptography/01-security-definitions/02-secd-perfect.md
source_hash: "23dc42d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

NO, OK ve MM kelimelerinden birini, düzgün dağılımlı bir anahtarla bir yerine koyma şifresi kullanarak şifreleyin. İki harfi eşit olan bir şifreli metin, mesajın MM olduğunu gösterir. İki harfi farklı olan bir şifreli metin MM'yi dışlar. Saldırgan, anahtar olmadan ve hiç hesap yapmadan bir şey öğrenmiştir. Bir şifreli metnin hiçbir şey öğretmemesi ne anlama gelirdi?

::: definition def:secd-perfect-secrecy (Mükemmel gizlilik)
$M$, $\mathcal{M}$ içinde herhangi bir dağılıma sahip rastgele bir mesaj olsun. $K$, $\mathrm{Gen}$ tarafından çekilen, $M$'den bağımsız bir anahtar olsun ve $C = \mathrm{Enc}(K, M)$ olsun; burada $\mathrm{Enc}$'in rastgele seçimleri $K$ ve $M$'den bağımsızdır. $M$'nin her dağılımı için $M$ ve $C$ değişkenleri bağımsızsa şifrenin **mükemmel gizlilik** (perfect secrecy) özelliği vardır:
$$ \Pr[M = m, C = c] = \Pr[M = m] \Pr[C = c] \quad \text{şunların hepsi için: } m \in \mathcal{M},\ c \in \mathcal{Y} . $$ {#eq:secd-perfect}
:::

Bu tanımdaki saldırgan şifreyi ve $M$'nin dağılımını bilir, bir tane şifreli metin $C$ görür ve hesaplama gücünün bir sınırı yoktur. $C$ bir mesajın olasılığını değiştirdiğinde kazanır. NO, OK ve MM kelimeleri, iki harf üzerindeki yerine koyma şifresinin mükemmel gizli olmadığını gösterir.

::: proposition prop:secd-perfect-forms (Denk biçimler)
Bir şifre için aşağıdakiler denktir.

1. Şifre mükemmel gizlidir.
2. $M$'nin her dağılımı, her $m$ ve $\Pr[C = c] > 0$ olan her $c$ için şifreli metin mesajın olasılığını değiştirmez: $\Pr[M = m \mid C = c] = \Pr[M = m]$.
3. Bütün $m, m' \in \mathcal{M}$ ve her $c \in \mathcal{Y}$ için $\Pr[\mathrm{Enc}(K, m) = c] = \Pr[\mathrm{Enc}(K, m') = c]$.
:::

::: proof
1 ve 2 denktir. $\Pr[C = c] > 0$ ise @eq:secd-perfect eşitliğini $\Pr[C = c]$ ile bölün. $\Pr[C = c] = 0$ ise @eq:secd-perfect eşitliğinin her iki tarafı 0'dır.

1, 3'ü gerektirir. $M$, $\mathcal{M}$ üzerinde düzgün dağılımlı olsun. $K$ ve $\mathrm{Enc}$'in seçimleri $M$'den bağımsız olduğundan, $M$ ile $C$'nin bağımsızlığı $\Pr[\mathrm{Enc}(K, m) = c] = \Pr[C = c \mid M = m] = \Pr[C = c]$ verir. Sağ taraf $m$'ye bağlı değildir.

3, 2'yi gerektirir. $q_c$, $\Pr[\mathrm{Enc}(K, m) = c]$ olasılığının bütün $m$'ler için ortak değeri olsun. $\Pr[C = c] > 0$ ve $\Pr[M = m] > 0$ olsun. Toplamları $\Pr[M = m'] > 0$ olan $m'$'ler üzerinden alın. Bayes kuralı (@thm:bayes) şunu verir:
$$ \Pr[M = m \mid C = c] = \frac{q_c \Pr[M = m]}{\sum_{m'} q_c \Pr[M = m']} = \Pr[M = m] . $$
$\Pr[M = m] = 0$ ise 2'nin her iki tarafı 0'dır.
:::

Biçim 3'ün içinde mesajların bir dağılımı yoktur. Bu biçim, herhangi iki mesajın şifreli metinlerinin aynı dağılıma sahip olduğunu söyler.

1926'da Vernam, mesaja anahtar harflerinden oluşan bir şerit ekleyen bir telgrafı anlattı [@vernam1926]. Mesaj kadar uzun ve bir kez kullanılan rastgele bir şeritle buna **tek kullanımlık anahtar** (one-time pad) denir. Onu herhangi bir sonlu grup için ifade ediyoruz. $n$ bitlik kelimeler için grup, $\oplus$ ile, yani bit bit modülo 2 toplamla $\{0, 1\}^n$'dir ve her eleman kendi tersidir.

::: theorem thm:secd-one-time-pad (Tek kullanımlık anahtar)
$G$, çarpımla yazılan sonlu bir grup olsun ve $\mathcal{K} = \mathcal{M} = \mathcal{Y} = G$ olsun. $\mathrm{Gen}$, $k \leftarrow G$ anahtarını düzgün dağılımla çeksin ve $\mathrm{Enc}(k, m) = mk$ ve $\mathrm{Dec}(k, c) = ck^{-1}$ olsun. Bu şifre mükemmel gizlidir ve her şifreli metin $G$ üzerinde düzgün dağılımlıdır.
:::

::: proof
Şifre doğrudur, çünkü $(mk)k^{-1} = m$. $m$ ve $c$'yi sabit tutalım. $mk = c$ denkleminin tek bir çözümü vardır: $k = m^{-1}c$. Bu yüzden $\Pr[\mathrm{Enc}(K, m) = c] = \Pr[K = m^{-1}c] = 1/\lvert G \rvert$. Bu, $m$'ye bağlı değildir, dolayısıyla @prop:secd-perfect-forms mükemmel gizliliği verir. $M$'nin $K$'den bağımsız herhangi bir dağılımı için $M$ üzerinden ortalama yine $1/\lvert G \rvert$ olur.
:::

::: example ex:secd-pad-table (Z/4 üzerinde tek kullanımlık anahtar)
Toplamla $G = \mathbb{Z}/4$ alın ve $M$'nin dağılımı $0.4, 0.3, 0.2, 0.1$ olsun; bunlar sırayla $0, 1, 2, 3$ değerlerinin olasılıklarıdır. @fig:secd-pad-table içindeki (a) paneli, düzgün dağılımlı bir anahtar için $M$ ve $C = M + K$ değişkenlerinin ortak dağılımını gösterir. Her satır sabittir: $m$'nin satırında dört kez $\Pr[M = m]/4$ bulunur. Her sütunun toplamı $1/4$'tür. $C = 0$ verildiğinde 0 mesajının olasılığı, önceki gibi, $0.1/0.25 = 0.4$'tür.

(b) panelinde anahtarın dağılımı $0.4, 0.2, 0.2, 0.2$'dir. Şimdi $\Pr[C = 0] = 0.16 + 0.06 + 0.04 + 0.02 = 0.28$. $C = 0$ verildiğinde 0 mesajının olasılığı $0.16/0.28 = 0.571429$'dur. Şifreli metin onu $0.4$'ten bu değere yükseltmiştir.
:::

::: figure fig:secd-pad-table {fig=c9-secd-pad-table width=0.94}
$\mathbb{Z}/4$ üzerinde $m$ mesajının (satırlar) ve $c = m + k$ şifreli metninin (sütunlar) ortak dağılımı. (a) Anahtar düzgün dağılımlıdır ve her satır sabittir. (b) 0 anahtarının olasılığı $0.4$, diğerlerinin her birininki $0.2$'dir ve köşegen bunu gösterir.
:::

Tek kullanımlık anahtarın iki bedeli vardır. Anahtar mesaj kadar uzundur ve bir kez işe yarar: aynı anahtarla elde edilen iki şifreli metin $m_1 m_2^{-1}$'i ele verir (@exr:secd-two-time). Daha iyi bir şifre var mıdır? Shannon 1949'da, gizlilik mükemmel olduğu sürece daha iyisinin olmadığını ispatladı [@shannon1949c].

::: theorem thm:secd-shannon (Shannon teoremi)
Bir şifre mükemmel gizli olsun.

1. Anahtarlarının sayısı en az mesajlarının sayısı kadardır: $\lvert \mathcal{K} \rvert \ge \lvert \mathcal{M} \rvert$.

Şimdi $(\mathrm{Gen}, \mathrm{Enc}, \mathrm{Dec})$, $\lvert \mathcal{K} \rvert = \lvert \mathcal{M} \rvert = \lvert \mathcal{Y} \rvert$ olan herhangi bir şifre olsun.

2. Bu şifre ancak ve ancak anahtar düzgün dağılımlıysa ve her $m \in \mathcal{M}$ ve $c \in \mathcal{Y}$ için $\mathrm{Enc}(k, m) = c$ olan tek bir $k$ anahtarı varsa mükemmel gizlidir.
:::

Madde 2'de şifreleme hiçbir rastgele seçim kullanmaz. Anahtarı sabit tutarsak, $\lvert \mathcal{M} \rvert$ mesajın olanaklı şifreli metinlerinin kümeleri, doğruluk gereğince ayrıktır ve boş değildir. Bunlar $\lvert \mathcal{M} \rvert$ elemanlı bir kümenin içindedir, bu yüzden her birinin tek bir elemanı vardır.

::: proof
Madde 1. Bir $m_0$ mesajını ve $\Pr[\mathrm{Enc}(K, m_0) = c] > 0$ olan bir $c$ şifreli metnini sabit tutalım. @prop:secd-perfect-forms içindeki biçim 3 gereğince her $m$ için $\Pr[\mathrm{Enc}(K, m) = c] > 0$ olur. Bu yüzden her $m$ için, $m$'nin $c$'ye dönüşebildiği bir $k_m$ anahtarı vardır ve doğruluk $\mathrm{Dec}(k_m, c) = m$ verir. $k_m = k_{m'}$ ise $m = \mathrm{Dec}(k_m, c) = \mathrm{Dec}(k_{m'}, c) = m'$ olur. Demek ki farklı mesajlar için $k_m$ anahtarları farklıdır ve $\lvert \mathcal{K} \rvert \ge \lvert \mathcal{M} \rvert$.

Madde 2, tam çözümüyle birlikte @exr:secd-shannon-second alıştırmasıdır.
:::

İspat bir saldırıdır. Anahtarlar mesajlardan az olduğunda $c$'nin şifresini her anahtarla çözün. Hiç ortaya çıkmayan mesajlar dışlanır. Günlük kullanımdaki şifrelerin anahtarları 128 ya da 256 bittir, bu yüzden bunların hiçbiri daha uzun mesajlar için mükemmel gizli değildir. Bölümün geri kalanı, kısa anahtarların ulaşabileceği daha zayıf bir tanım bulur.

::: pitfall pit:secd-perfect (Mükemmel gizlilik bir tane şifreli metni kapsar)
@def:secd-perfect-secrecy bir tane şifreli metinden ve yalnızca dinleyen bir saldırgandan söz eder. Bitler üzerindeki tek kullanımlık anahtarda $c$'nin bir bitini çeviren kişi, mesajın aynı bitini çevirir. Bölüm 4 bu saldırıyı ele alır.
:::

::: check chk:secd-perfect
1. $\mathcal{M}$, iki harfli bütün kelimelerin kümesi olsun. Yerine koyma şifresi için hangi mesaj ikilisi ve hangi şifreli metin @prop:secd-perfect-forms içindeki biçim 3'ü bozar?
2. Bir kullanıcı, mesajı olduğu gibi bıraktığı için 0 anahtarını $\{0, 1\}^8$ üzerindeki tek kullanımlık anahtardan çıkarıyor. Yeni şifre mükemmel gizli midir?
3. Bir şifre haftanın yedi gününden birini gönderiyor. Mükemmel gizlilik için en az kaç anahtar gerekir ve hangi şifrenin anahtar sayısı bu kadardır?
:::
