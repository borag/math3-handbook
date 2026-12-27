---
title: "Dallanma kuralı ve Young kuralı"
source: content/A8-representations-of-finite-groups/09-young-tableaux/05-ytab-rules.md
source_hash: "822b8a40"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Standart taban, $S^\lambda$'nın, $n$'yi sabit bırakan permütasyonların $S_{n - 1}$ alt grubu altında nasıl davrandığını söyler. Tablolarla ikinci bir sayım, $\chi^\lambda$ karakterlerinin $\xi^\mu$ permütasyon karakterlerindeki katlılıklarını bulur.

## En büyük sayıyı çıkarma

$\lambda$'nın bir kutusu hem satırının hem sütununun son kutusuysa ona köşe denir. $r_1 < r_2 < \dots < r_m$ köşelerin satırları, $\lambda^i$ de $\lambda$'dan $r_i$ satırındaki köşe çıkarılınca kalan bölüntü olsun. Standart bir tabloda $n$ en büyük sayıdır, dolayısıyla bir köşededir. Onu çıkarmak, şekli bir $\lambda^i$ olan standart bir tablo verir ve şekli $\lambda^i$ olan her standart tablo bu yolla bir kez elde edilir.

::: theorem thm:ytab-branching (Dallanma kuralı) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
$\lambda$, $n \ge 2$ sayısının bir bölüntüsü, $\lambda^1, \dots, \lambda^m$ de yukarıdaki gibi olsun. O zaman
$$ \operatorname{Res}^{S_n}_{S_{n - 1}} S^\lambda \cong S^{\lambda^1} \oplus \dots \oplus S^{\lambda^m}, \qquad \operatorname{Res}^{S_n}_{S_{n - 1}}\chi^\lambda = \sum_{i = 1}^m \chi^{\lambda^i} . $$
:::

::: proof
$i = 0, \dots, m$ için $V^{(i)}$, $n$'nin $r_1, \dots, r_i$ satırlarından birinde bulunduğu standart $t$'lerin $e_t$'lerinin gerdiği uzay olsun. Demek ki $V^{(0)} = 0$ ve $V^{(m)} = S^\lambda$'dır. @thm:ytab-standard-basis gereğince $\dim V^{(i)} = f^{\lambda^1} + \dots + f^{\lambda^i}$ olur.

Tabloitler üzerinde bir $\theta_i: M^\lambda \to M^{\lambda^i}$ doğrusal dönüşümü tanımlayın: $n$, $\{t\}$'nin $r_i$ satırındaysa $\theta_i\{t\}$, $\{t\}$'den $n$ çıkarılınca kalan tabloittir; değilse $0$'dır. Her $\sigma \in S_{n - 1}$, $n$'yi sabit bırakır, dolayısıyla $\theta_i$, $S_{n - 1}$'in temsillerinin bir homomorfizmasıdır. $t$ standart ve $n$, $r_j$ satırının ve $c = \lambda_{r_j}$ sütununun köşesinde olsun. $e_t$'nin tabloitleri $q \in C_t$ için $\{qt\}$'lerdir ve $n$, $qt$'nin $c$ sütunundadır.

- $j = i$ ise $n$, ancak ve ancak $q$, $n$'yi sabit bırakıyorsa $qt$'nin $r_i$ satırındadır. Bu $q$'lar, $t$'den $n$ çıkarılınca kalan $t'$ tablosunun sütun grubunu oluşturur. Demek ki $\theta_i(e_t) = e_{t'}$ olur.
- $j < i$ ise $\lambda_{r_i} < \lambda_{r_j} = c$'dir, dolayısıyla $c$ sütununun $r_i$ satırında kutusu yoktur ve $\theta_i(e_t) = 0$ olur.

Demek ki $\theta_i$, $V^{(i)}$'yi, şekli $\lambda^i$ olan standart politabloitlerin gerdiği uzayın, yani $S^{\lambda^i}$'nin üzerine götürür ve $V^{(i - 1)}$ onun çekirdeğindedir. $\theta_i$'nin $V^{(i)}$ üzerindeki çekirdeğinin boyutu $\dim V^{(i)} - f^{\lambda^i} = \dim V^{(i - 1)}$'dir, dolayısıyla bu çekirdek $V^{(i - 1)}$'dir.

Şimdi $V^{(m)} = S^\lambda$, $S_{n - 1}$ altında değişmezdir. $V^{(i)}$ değişmez ise $V^{(i)}$ üzerindeki bir homomorfizmanın çekirdeği olan $V^{(i - 1)}$ de değişmezdir. Aşağıya doğru tümevarımla her $V^{(i)}$ değişmezdir ve $\theta_i$, $V^{(i)}/V^{(i - 1)} \cong S^{\lambda^i}$ izomorfizmasını indükler. Maschke teoremi (@thm:msk-maschke) gereğince $V^{(i)} \cong V^{(i - 1)} \oplus S^{\lambda^i}$ olur ve iddia çıkar.
:::

Bu, **dallanma kuralı**dır (branching rule). İndirgenemez bileşenler birbirinden farklıdır, dolayısıyla kısıtlamada katlılığı birden büyük bir bileşen yoktur. @fig:ytab-branching, kuralı @sec:symr-lattice kısmındaki Young kafesinin ayrıtları olarak gösterir. $\chi^\lambda$'yı $S_n$'den $S_{n - 1}$'e, sonra $S_{n - 2}$'ye ve böylece $S_1$'e kadar kısıtlayın. Sonunda elde edilen bileşenler, $\emptyset$'den $\lambda$'ya çıkan yollardır; dolayısıyla yine $\chi^\lambda(1) = f^\lambda$ olur. Standart tabanda her yol bir standart tablodur.

::: figure fig:ytab-branching {fig=a8-ytab-branching width=0.95}
Düzey $0$'dan düzey $5$'e Young kafesi. $\mu$, $\lambda$'dan bir kutu çıkarılınca kalan diyagram olduğunda bir ayrıt $\mu$'yü $\lambda$'ya bağlar. Dallanma kuralı gereğince $\chi^\lambda$'nın $S_{n - 1}$'e kısıtlamasının indirgenemez bileşenleri, bir düzey aşağıda $\lambda$'ya bağlı olan diyagramlardır. $(3, 2)$'nin altındaki kalın ayrıtlar, $\chi^{(3, 2)}$'nin $S_4$'e kısıtlamasının $\chi^{(3, 1)} + \chi^{(2, 2)}$ olduğunu gösterir.
:::

::: proposition prop:ytab-sum-squares (Karelerin toplamı) {lean="none: the proof needs the dimensions of the Specht modules or the Robinson-Schensted correspondence, which Mathlib does not have, and is left to a later pass"}
Her $n \ge 1$ için
$$ \sum_{\lambda \vdash n} (f^\lambda)^2 = n! . $$
:::

::: proof
@thm:ytab-irreducible ve @cor:ytab-dimension gereğince $S_n$'nin indirgenemez karakterleri, $\chi^\lambda(1) = f^\lambda$ olan $\chi^\lambda$'lardır. @cor:chor-sum-squares sonucunu $G = S_n$'ye uygulayın.
:::

$n = 4$ için bu, $1 + 9 + 4 + 9 + 1 = 24$'tür. @exr:ytab-sum-squares-lattice özdeşliği kafesten ispatlar, bağlantı kısmı ise birebir örten bir eşleme verir.

## Kostka sayıları

$\mu = (\mu_1, \dots, \mu_l)$, $n$'nin bir bölüntüsü olsun. $\lambda$'nın, içeriği $\mu$ olan bir doldurması, $i = 1, \dots, l$ için $i$ sayısını $\lambda$'nın $\mu_i$ tane kutusuna yazar.

::: definition def:ytab-kostka (Kostka sayısı)
$\lambda$ ve $\mu$, $n$'nin bölüntüleri olsun. $\lambda$'nın, içeriği $\mu$ olan, satırları soldan sağa zayıf biçimde ve sütunları yukarıdan aşağıya kesin biçimde artan doldurmalarının $K_{\lambda\mu}$ sayısına **Kostka sayısı** (Kostka number) denir.
:::

::: lean def:ytab-kostka
:::

İçeriği $(1^n)$ olan bir doldurma, $1, \dots, n$ sayılarıyla bir doldurmadır, dolayısıyla $K_{\lambda(1^n)} = f^\lambda$ olur. $\lambda = (3, 1)$ ve $\mu = (2, 1, 1)$ için iki $1$, en üst satırın ilk iki kutusunu doldurur ve doldurmalar $112|3$ ve $113|2$'dir. Demek ki $K_{(3, 1)(2, 1, 1)} = 2$'dir.

Böyle bir doldurmada $c$ sütununun elemanları kesin biçimde artar, dolayısıyla $r$ satırındaki eleman en az $r$'dir. Demek ki $\le k$ olan elemanlar ilk $k$ satırdadır ve $\mu_1 + \dots + \mu_k \le \lambda_1 + \dots + \lambda_k$ olur. Dolayısıyla $K_{\lambda\mu} \ne 0$ olması $\lambda \trianglerighteq \mu$ olmasını gerektirir. $\lambda = \mu$ ise her $k$ için $\le k$ olan elemanlar ilk $k$ satırı doldurur, dolayısıyla $i$ satırında yalnızca $i$ vardır ve $K_{\lambda\lambda} = 1$ olur. Kostka sayılarının matrisi baskınlık sıralamasında birim üçgenseldir.

## Young kuralı

::: theorem thm:ytab-young-rule (Young kuralı) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
$n$'nin her $\mu$ bölüntüsü için
$$ \xi^\mu = \sum_{\lambda \vdash n} K_{\lambda\mu}\,\chi^\lambda . $$ {#eq:ytab-young-rule}
:::

::: proof
$R_1, \dots, R_l$, $S_\mu$ Young alt grubunun (@def:symr-young-subgroup) blokları olsun. @thm:indr-frobenius-reciprocity ve @prop:msk-invariants-dim gereğince $\chi^\lambda$'nın $\xi^\mu = \operatorname{Ind}_{S_\mu}^{S_n} 1$ içindeki katlılığı şudur:
$$ \langle 1, \operatorname{Res}_{S_\mu}\chi^\lambda \rangle_{S_\mu} = \dim (S^\lambda)^{S_\mu} . $$
Şekli $\lambda$ olan bir $s$ tablosu için $T(s)$, her elemanın yerine, içinde bulunduğu $R_i$ bloğunun $i$ indisini koyan doldurma olsun. İçeriği $\mu$'dür. $P = \sum_{\sigma \in S_\mu}\sigma$ olsun. O zaman $P/|S_\mu|$, $S^\lambda$'nın $(S^\lambda)^{S_\mu}$ üzerine bir izdüşümüdür ve $E_s = Pe_s$ şu özellikleri taşır.

1. $T(s) = T(s')$ ise bir $\sigma \in S_\mu$ için $s' = \sigma s$ ve $E_{s'} = P\sigma e_s = E_s$ olur. Demek ki $T = T(s)$ için $E_T$ yazabiliriz.
2. $s$'nin bir sütununda aynı bloktan iki $a, b$ elemanı varsa $\tau = (a\ b)$, $S_\mu \cap C_s$'dedir. @lem:ytab-polytabloid-action gereğince $E_s = P\tau e_s = -E_s$, dolayısıyla $E_s = 0$ olur.
3. $s$ standart ise, bloklar aralık olduğundan, $T(s)$'nin satırları ve sütunları zayıf biçimde artar. Üstelik $E_s \ne 0$ ise madde 2 gereğince sütunlar kesin biçimde artar.

Madde 1-3 ve @thm:ytab-standard-basis gereğince $(S^\lambda)^{S_\mu}$, @def:ytab-kostka tanımındaki $K_{\lambda\mu}$ tane $T$ doldurmasının $E_T$'leri tarafından gerilir. Geriye bu $E_T$'lerin bağımsız olduğunu göstermek kalır.

$S_\mu$'nün, şekli $\lambda$ olan tabloitler üzerindeki yörüngeleri, içeriği $\mu$ olan $U$ doldurmalarının $[U]$ satır sınıflarına karşılık gelir; burada $[U]$ yalnızca her satırın hangi sayıları içerdiğini kaydeder. $O_{[U]}$, yörüngedeki tabloitlerin toplamı olsun. O zaman $P\{s\}$, $O_{[T(s)]}$'nin pozitif bir katıdır, dolayısıyla $E_T = \sum_{q \in C_s}\varepsilon(q)\,P\{qs\}$, $O_{[T \circ q]}$'ların bir bileşimidir; burada $T \circ q$, her sütunu $q$ ile permüte edilmiş $T$'dir. Satır sınıflarını @sec:ytab-basis kısmındaki tabloitler gibi sıralayın: $m_{rk}(U)$, ilk $r$ satırdaki $\le k$ olan elemanların sayısı olsun ve bütün $r, k$ için $m_{rk}(U) \ge m_{rk}(V)$ ise $[U] \trianglerighteq [V]$ yazın.

$T$ bu doldurmalarımızdan biri, $U = T \circ q$ olsun. $T$'nin $c$ sütununda $\le k$ olan $a_c(k)$ eleman en üstteki $a_c(k)$ kutudadır. $U$'nun $c$ sütununda bunlar herhangi bir yerdedir, dolayısıyla en çok $\min(a_c(k), r)$ tanesi ilk $r$ satırdadır. $c$ üzerinden toplayınca $m_{rk}(U) \le m_{rk}(T)$ olur. Bütün $r$ ve $k$ için eşitlik varsa, her $k$ için $U$'nun her sütununda $\le k$ olan elemanlar en üsttedir; dolayısıyla her sütun artar ve $U = T$ olur. $T$'nin bir sütununun elemanları birbirinden farklıdır, dolayısıyla bu yalnızca $q = 1$ için olur. Demek ki $O_{[T]}$, $E_T$'de sıfırdan farklı bir katsayıyla geçer ve $E_T$'deki öteki her $O_{[U]}$ için $[U] \triangleleft [T]$'dir. $T$'nin satırları arttığından $T$, $[T]$ tarafından belirlenir. Şimdi @thm:ytab-standard-basis teoremindeki bağımsızlık argümanı, bir $\sum b_T E_T = 0$ bağıntısındaki maksimal bir $[T]$'ye uygulanır.
:::

Bir $v \in (S^\lambda)^{S_\mu}$ vektörü, satırları $R_1, \dots, R_l$ olan tabloidi $v$'ye gönderen $M^\mu \to S^\lambda$ homomorfizmasını tanımlar. Eşlenik operatör alma farkıyla bunlar James'in yarı standart $S^\lambda \to M^\mu$ homomorfizmalarıdır ve $E_T$'ler bunların bir tabanını verir.

Bu, **Young kuralı**dır (Young's rule). @def:ytab-kostka tanımından sonraki açıklamalar gereğince bu kural @prop:symr-triangular önermesini inceltir: oradaki $m_{\mu\lambda}$ tam sayısı $K_{\lambda\mu}$'dür. $\mu = (2, 1, 1)$ için $1123$, $112|3$, $113|2$, $11|23$ ve $11|2|3$ doldurmaları şunu verir:
$$ \xi^{(2, 1, 1)} = \chi^{(4)} + 2\chi^{(3, 1)} + \chi^{(2, 2)} + \chi^{(2, 1, 1)} , $$
ve bu, @sec:symr-tables kısmındaki ayrışımdır. $\mu = (1^n)$ için Young kuralı, $\chi^\lambda$'nın düzenli karakterde $f^\lambda$ kez geçtiğini söyler. Paketin `Kostka` Go fonksiyonu doldurmaları sayar ve test, $n \le 7$ için @eq:ytab-young-rule eşitliğini kontrol eder.

::: check chk:ytab-rules
1. $\chi^{(3, 2)}$'yi dallanma kuralıyla $S_4$'e kısıtlayın ve dereceleri karşılaştırın.
2. $K_{(3, 2)(2, 2, 1)}$'i hesaplayın.
3. Hangi $\lambda \vdash 4$ için $K_{\lambda(2, 2)} \ne 0$'dır? $\xi^{(2, 2)}$'yi ayrıştırın.
:::
