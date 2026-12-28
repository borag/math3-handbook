---
title: "Çözülebilir radikal"
source: content/A15-finite-group-theory/07-fitting-subgroups/08-gfit-radical.md
source_hash: "d70a5129"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Mertebesi 1440 olan iki grup $A_5 \times S_4$ ve $\operatorname{Aut}(A_6)$'dır. Birincisinde çözülebilir bir grup ile basit bir grup yan yana durur. İkincisinin $1$'den başka çözülebilir normal alt grubu yoktur. Genel bir grup için önce alttaki çözülebilir kısmı çıkarıyoruz. Kalanın açık bir biçimi vardır.

## En büyük çözülebilir normal alt grup

$M$ ve $N$, sonlu bir $G$ grubunun çözülebilir normal alt grupları olsun. $MN/N \cong M/(M \cap N)$ bölüm grubu çözülebilirdir, $N$ de öyledir. Demek ki @thm:solv-closure gereğince $MN$ çözülebilirdir. Böylece bütün çözülebilir normal alt grupların çarpımı çözülebilirdir.

::: definition def:gfit-radical (Çözülebilir radikal) {lean="none: Mathlib has no solvable radical of a group"}
Sonlu bir $G$ grubunun en büyük çözülebilir normal alt grubuna $G$'nin **çözülebilir radikal**i (solvable radical) denir. Bunu $R(G)$ ile gösteririz.
:::

Bu, karakteristik bir alt gruptur ve $F(G) \le R(G)$'dir. $G$ grubu ancak ve ancak $R(G) = G$ ise çözülebilirdir. $G/R(G)$ bölüm grubunun radikali $1$'dir: $N/R(G)$ onun çözülebilir bir normal alt grubu ise $N$ çözülebilirdir ve $N \le R(G)$ olur.

Kısım 7.2'nin Fitting serisi her sonlu grupta anlamlıdır. $N$'de durursa $N$ çözülebilirdir ve $F(G/N) = 1$'dir. Demek ki $G/N$'nin $1$'den başka değişmeli normal alt grubu yoktur. $1$'den farklı çözülebilir bir normal alt grup böyle birini, yani türetilmiş serisinin $1$ olmayan son terimini içerirdi. Demek ki $R(G/N) = 1$ ve $N = R(G)$'dir. Fitting serisi her zaman radikale kadar tırmanır.

## Radikalin üzerinde

::: theorem thm:gfit-radical-series (Dört katman) {lean="none: not in Mathlib"}
$G$, $R = R(G)$ olan sonlu bir grup olsun ve $S$, $R \le S$ ve $S/R = \operatorname{Soc}(G/R)$ olan normal alt grup olsun.

1. Değişmeli olmayan basit $T_i$ grupları ve $k \ge 0$ ile $S/R = F^*(G/R) = T_1 \times \dots \times T_k$'dir. $k = 0$ ise $G = R$'dir.
2. Eşleme, birebir olan bir $G/R \to \operatorname{Aut}(S/R)$ homomorfizması verir.
3. $G$ grubu $T_1, \dots, T_k$'yi permüte eder. $K$, her $T_i$'yi kendisine gönderen elemanların grubu olsun. O zaman $G/K$, $S_k$'nin bir alt grubuna ve $K/S$, $\operatorname{Out}(T_1) \times \dots \times \operatorname{Out}(T_k)$'nin bir alt grubuna izomorftur.
4. Schreier sanısını $T_1, \dots, T_k$ grupları için varsayın, yani bütün $\operatorname{Out}(T_i)$'lerin çözülebilir olduğunu varsayın. O zaman $K/S$ çözülebilirdir.
:::

::: proof
$\bar{G} = G/R$ olsun. $R(\bar{G}) = 1$ ve dolayısıyla $F(\bar{G}) = 1$'dir. @cor:gfit-socle gereğince $\operatorname{Soc}(\bar{G})$ ve $F^*(\bar{G})$ grupları eşittir ve $\bar{G}$'nin $T_1, \dots, T_k$ bileşenlerinin direkt çarpımıdır. Bunlar değişmeli olmayan basit gruplardır. $\bar{S}$ bu çarpım olsun. @thm:gfit-bender gereğince $\bar{S}$'nin $\bar{G}$'deki merkezleyeni $\bar{S}$'nin içindedir, dolayısıyla $Z(\bar{S}) = 1$'dir. $k = 0$ için bu, $\bar{G} = 1$ olduğunu söyler. Genel durumda $\bar{G}$'nin $\bar{S}$ üzerinde sadık olarak etki ettiğini söyler. Bu, madde 1 ve 2'yi ispatlar.

$\bar{G}$ grubu bileşenlerini permüte eder ve $K/R$ bu etkinin çekirdeğidir. Demek ki $G/K$, $S_k$'ye gömülür. $K$'nin bir elemanı her $T_i$ üzerinde bir otomorfizmayla etki eder. Şu homomorfizmayı elde ederiz:
$$
K/R \to \operatorname{Aut}(T_1) \times \dots \times \operatorname{Aut}(T_k) .
$$ {#eq:gfit-kernel-action}
Madde 2 gereğince birebirdir ve $S/R$'yi $\operatorname{Inn}(T_1) \times \dots \times \operatorname{Inn}(T_k)$ üzerine gönderir. Bu gruplara göre bölüm gruplarını alarak madde 3'ü elde ederiz. Madde 4'te $K/S$ grubu, çözülebilir grupların bir direkt çarpımının bir alt grubuna izomorftur, dolayısıyla çözülebilirdir.
:::

1-3. maddeler sınıflandırmaya bağlı değildir. Sanıyı yalnızca madde 4 kullanır ve orada bir varsayımdır. Demek ki her sonlu grubun bir normal serisi vardır, bkz. @fig:gfit-radical:
$$
1 \le R \le S \le K \le G
$$ {#eq:gfit-four-layers}
Burada $R$ çözülebilir bir grup, $S/R$ değişmeli olmayan $k$ basit grubun bir çarpımı, $K/S$ dış otomorfizmalardan oluşan bir grup ve $G/K$ derecesi $k$ olan bir permütasyon grubudur. Değişmeli olmayan basit bir grubun en az 60 elemanı vardır (@prop:syl-not-simple), dolayısıyla $60^k \le |G|$'dir. $k \le 4$ için $S_k$ grubu çözülebilirdir. O zaman, madde 4'ün varsayımı altında, $G/S$ çözülebilirdir.

::: figure fig:gfit-radical {fig=a15-gfit-radical width=0.75}
Sonlu bir grubun dört katmanı. Sağdaki sayılar, mertebesi 460 800 olan $\mathrm{GL}_2(5) \wr \mathbb{Z}/2$ grubu için katmanların mertebeleridir.
:::

::: example ex:gfit-radical ($\mathrm{GL}_2(5)$ grubu)
$G = \mathrm{GL}_2(5)$, mertebesi 480 olan bir grup olsun ve $C$, dört skaler matrisin grubu olsun. O zaman $C \le R(G)$'dir. $\bar{G} = G/C$ görüntüsünün mertebesi 120'dir ve bu grup $\mathrm{SL}_2(5)$'in $\bar{S} \cong A_5$ görüntüsünü içerir.

$\bar{N}$, $\bar{G}$'nin çözülebilir bir normal alt grubu olsun. $\bar{S}$ basit grubuyla $1$'de kesişir, dolayısıyla $\bar{S}$ ile değişmelidir. $g \in G$, görüntüsü $\bar{N}$'de olan bir matris olsun ve $h = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ya da onun devriği olsun. O zaman $\lambda \in \mathbb{F}_5^\times$ olmak üzere $ghg^{-1} = \lambda h$ olur. İzler $2 = 2\lambda$ verir, dolayısıyla $\lambda = 1$'dir. Demek ki $g$ bu iki matrisle değişmelidir ve bir skaler matristir. Böylece $\bar{N} = 1$ olur.

Demek ki $R(G) = C$'nin mertebesi 4'tür ve $k = 1$ ile $S/R \cong A_5$'tir. Son $K/S = G/S$ katmanının mertebesi $480/(4 \cdot 60) = 2$'dir.
:::

$W = \mathrm{GL}_2(5) \wr \mathbb{Z}/2$'de dört katmanın hepsi görünür. Radikal, mertebesi 16 olan $C \times C$'dir. $S/R \cong A_5 \times A_5$ bölüm grubunun mertebesi 3600'dür ve $K$ taban grubudur, dolayısıyla $K/S$'nin mertebesi $2 \cdot 2 = 4$'tür. İki koordinatın yerlerini değiştiren eleman $|G/K| = 2$ verir. Gerçekten de $16 \cdot 3600 \cdot 4 \cdot 2 = 460\,800 = 480^2 \cdot 2$'dir.

::: pitfall pit:gfit-radical (Radikal bir direkt çarpan değildir)
$A_5 \times S_4$'te radikalin, normal bir alt grup olan bir tümleyeni vardır. Genel olarak buna benzer bir şey doğru değildir. $\mathrm{SL}_2(5)$'te $\{\pm I\}$ radikalinin hiçbir tümleyeni yoktur, çünkü mertebesi 2 olan tek eleman $-I$'dır. Gerçekten de $g^2 = I$ olan bir $g$ matrisi, özdeğerleri $\pm 1$ olmak üzere köşegenleştirilebilirdir ve $\det g = 1$ geriye yalnızca $\pm I$'yı bırakır. Demek ki $R$'yi ve $G/R$'yi biliriz, ama birbirlerine nasıl yapıştırıldıklarını bilmeyiz.
:::

::: check chk:gfit-radical
1. $S_5 \times S_4$'ün çözülebilir radikalini ve dört katmanın mertebelerini bulun.
2. $|G| < 60$ olsun. @thm:gfit-radical-series, $G$ hakkında ne söyler?
3. $G$ hemen hemen basit olsun. $R$, $k$ ve $K$ nedir?
:::
