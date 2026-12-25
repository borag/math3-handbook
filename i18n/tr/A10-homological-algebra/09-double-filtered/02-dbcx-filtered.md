---
title: "Filtrelenmiş bir kompleks"
source: content/A10-homological-algebra/09-double-filtered/02-dbcx-filtered.md
source_hash: "df9393c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Filtrasyonlar

Bir halka üzerindeki modüllerle çalışıyoruz.

::: definition def:dbcx-filtered (Filtrelenmiş kompleks)
Bir **filtrelenmiş kompleks** (filtered complex), $p \in \mathbb{Z}$ için $F^pC$ alt kompleksleriyle birlikte, her $p$ için $F^pC \supseteq F^{p+1}C$ olan bir $C$ kompleksidir. $F^pC/F^{p+1}C$ bölüm kompleksi onun $p$ *katman*ıdır. Filtrasyon

1. her $n$ için $F^sC^n = C^n$ ve $F^tC^n = 0$ olan $s \leq t$ varsa bir **sınırlı filtrasyon**dur (bounded filtration);
2. her $n$ için $F^tC^n = 0$ olan bir $t$ varsa *alttan sınırlı*dır;
3. $\bigcup_p F^pC = C$ ise *tüketen* bir filtrasyondur.

Filtrelenmiş komplekslerin bir morfizması, her $p$ için $f(F^pC) \subseteq F^pC'$ olan bir $f\colon C \to C'$ kompleks morfizmasıdır.
:::

::: lean def:dbcx-filtered
:::

$s$ ve $t$ sayıları $n$'ye bağlı olabilir. Sınırlı bir filtrasyon alttan sınırlıdır ve tüketendir. @fig:dbcx-filtration katmanları gösterir. $C$'nin filtrasyonu kohomolojinin bir filtrasyonunu verir:
$$ F^pH^n(C) = \operatorname{im}\big(H^n(F^pC) \to H^n(C)\big) . $$ {#eq:dbcx-limit-filtration}
Bunlar $F^pC$'de bir koçevrimi olan sınıflardır.

::: figure fig:dbcx-filtration {fig=a10-dbcx-filtration width=0.95}
Üç katmanlı bir filtrelenmiş kompleks. Her sütun, $0$, $1$ ve $2$ katmanlarının parçalarına kesilmiş bir $C^n$ terimidir. Diferansiyel aynı katmana ya da sonraki bir katmana gider, asla geri gitmez.
:::

## Sayfalar

Bölüm 8, $H(F^pC)$ gruplarının tam çiftinden bir spektral dizi elde etti. Filtrelenmiş bir kompleks için sayfaların yalnızca $C$'nin elemanlarını kullanan bir betimlemesi vardır. $r \geq -1$ için şu olsun:
$$ Z_r^{p,q} = \{x \in F^pC^{p+q} : dx \in F^{p+r}C\} . $$ {#eq:dbcx-cycles}
$Z_r^{p,q}$'nun elemanları koçevrim değildir, ama @fig:dbcx-cycles içindeki gibi diferansiyelleri en az $r$ katman düşer. $r = 0$ ve $r = -1$ için koşul boştur ve $Z_r^{p,q} = F^pC^{p+q}$'dur.

::: figure fig:dbcx-cycles {fig=a10-dbcx-cycles width=0.9}
Diferansiyelleri $r$ katman düşen elemanlar. $dx$ iki katman ileride olduğundan $x$ elemanı $Z_2^{p,q}$'dadır. $z$ elemanı $r - 1 = 1$ katman önce başlar ve $dz$, $F^pC$'dedir. $2$. sayfada $dz$'nin sınıfı $0$'dır.
:::

::: theorem thm:dbcx-filtered (Filtrelenmiş bir kompleksin spektral dizisi) {lean="none: Mathlib has the spectral sequence of a spectral object, but not the spectral sequence of a filtered complex with its pages"}
$C$ filtrelenmiş bir kompleks olsun. $r \geq 0$ için şunu koyun:
$$ E_r^{p,q} = Z_r^{p,q} \,\big/\, \big( Z_{r-1}^{p+1,q-1} + d Z_{r-1}^{p-r+1,\,q+r-2} \big) . $$ {#eq:dbcx-page}
O zaman $d$, $d_r\colon E_r^{p,q} \to E_r^{p+r,\,q-r+1}$ homomorfizmalarını indükler ve bunlar $0$'da başlayan bir spektral dizinin sayfalarıdır. İlk iki sayfası şunlardır:
$$ E_0^{p,q} = F^pC^{p+q}/F^{p+1}C^{p+q}, \qquad E_1^{p,q} = H^{p+q}(F^pC/F^{p+1}C) . $$ {#eq:dbcx-first-pages}
Filtrelenmiş komplekslerin bir morfizması spektral dizilerin bir morfizmasını indükler.
:::

::: proof
İkinci indisi toplam derece verdiğinden yalnızca birinci indisi yazarız. $N_r^p = Z_{r-1}^{p+1} + dZ_{r-1}^{p-r+1}$ payda olsun. Bunun iki parçası da $Z_r^p$'dedir.

*$d_r$ dönüşümü.* $x \in Z_r^p$ ise $dx \in F^{p+r}C$ ve $ddx = 0$'dır, dolayısıyla $dx \in Z_r^{p+r}$'dir. $d$ dönüşümü $Z_{r-1}^{p+1}$'i, $N_r^{p+r}$'nin bir parçası olan $dZ_{r-1}^{(p+r)-r+1}$'e, $dZ_{r-1}^{p-r+1}$'i ise $0$'a gönderir. Demek ki $d_r[x] = [dx]$ iyi tanımlıdır ve $d_rd_r = 0$'dır.

*Çekirdek.* $d_r[x] = 0$ olsun. O zaman $y \in Z_{r-1}^{p+r+1}$ ve $z \in Z_{r-1}^{p+1}$ olmak üzere $dx = y + dz$'dir. Demek ki $x - z \in F^pC$ ve $d(x - z) = y \in F^{p+r+1}C$'dir. Böylece $x - z \in Z_{r+1}^p$'dir ve sınıfı $x$'inkiyle aynıdır. Tersine $x \in Z_{r+1}^p$ ise $dx \in Z_{r-1}^{p+r+1}$ ve $d_r[x] = 0$'dır. Demek ki çekirdek, $Z_{r+1}^p$'nin $E_r^p$'deki görüntüsüdür.

*Kohomoloji.* Varan $d_r$'nin görüntüsü $dZ_r^{p-r}$'nin görüntüsüdür. $dZ_{r-1}^{p-r+1} \subseteq dZ_r^{p-r}$'dir. Demek ki konumdaki kohomoloji, $Z_{r+1}^p$'nin $Z_{r-1}^{p+1} + dZ_r^{p-r}$ ile kesişimine göre bölüm modülüdür. $dZ_r^{p-r} \subseteq Z_{r+1}^p$ olduğundan bu kesişim şudur:
$$ \big(Z_{r-1}^{p+1} \cap Z_{r+1}^p\big) + dZ_r^{p-r} = Z_r^{p+1} + dZ_r^{p-r} = N_{r+1}^p . $$
Demek ki kohomoloji $E_{r+1}^p$'dir.

*İlk sayfalar.* $r = 0$ için payda $F^{p+1}C + dF^{p+1}C = F^{p+1}C$'dir. $r = 1$ için $E_1^p = Z_1^p/(F^{p+1}C + dF^pC)$'dir. Pay, $F^pC$'nin $F^{p+1}C$'ye göre koçevrim olan elemanlarından, payda ise $F^{p+1}C$'ye göre kosınır olanlarından oluşur.

Filtrelenmiş komplekslerin bir $f$ morfizması $C$'nin $Z_r^p$'lerini ve $N_r^p$'lerini $C'$'nünkilerin içine götürür.
:::

Demek ki $r$. sayfadaki bir sınıfın $dx \in F^{p+r}C$ olan bir $x$ temsilcisi vardır ve $d_r$ onu $dx$'in sınıfına gönderir. Diferansiyeli yalnızca bir katman düşen bir $x$'in, ondan sonraki bir katmanın bir elemanı kadar farklı olan daha iyi bir temsilcisi olabilir.

::: proposition prop:dbcx-first-differential (Birinci diferansiyel) {lean="none: the statement uses the spectral sequence of a filtered complex in an abelian category, which Mathlib does not have"}
$d_1\colon H^{p+q}(F^pC/F^{p+1}C) \to H^{p+q+1}(F^{p+1}C/F^{p+2}C)$ dönüşümü, aşağıdaki dizinin bağlantı morfizmasıdır:
$$ 0 \to F^{p+1}C/F^{p+2}C \to F^pC/F^{p+2}C \to F^pC/F^{p+1}C \to 0 . $$ {#eq:dbcx-two-layers}
:::

::: proposition prop:dbcx-couple-agrees (Çiftle uyuşma) {lean="none: the statement uses exact couples, which Mathlib does not have"}
@eq:spsq-filtered-couple tam çiftinin spektral dizisinin $r \geq 1$ için sayfaları, aynı diferansiyellerle, @eq:dbcx-page içindekilerdir.
:::

@exr:dbcx-first-differential ve @exr:dbcx-couple-agrees ispatları ister.

::: example ex:dbcx-two-adic (İkinin kuvvetleri)
$C$, $0$ ve $1$ derecelerinde $\mathbb{Z}/8 \xrightarrow{m} \mathbb{Z}/8$ olsun; $0 \leq p \leq 3$ için $F^pC = 2^pC$'dir. Üç katman vardır ve her biri iki derecede de $\mathbb{Z}/2$'dir. $p$ katmanının üreteci $2^p$'nin sınıfıdır.

$m = 2$ için diferansiyel her katmanda $0$'dır, dolayısıyla $E_1 = E_0$'dır. $d(2^p) = 2^{p+1}$'dir, dolayısıyla $p = 0, 1$ için $d_1$, $0$ derecesindeki $p$ katmanından $1$ derecesindeki $p + 1$ katmanına bir izomorfizmadır. $2$. sayfada kalanlar, $0$ derecesinde ve $2$ katmanında $4$'ün sınıfı ve $1$ derecesinde ve $0$ katmanında $1$'in sınıfıdır. Bu, $E_\infty$'dur. Gerçekten $H^0(C) = \{0, 4\}$ ve $H^1(C) = (\mathbb{Z}/8)/2$'dir.

$m = 4$ için $d(2^p) = 2^{p+2}$'dir. Demek ki $d_1 = 0$'dır ve $d_2$, $0$ katmanından $2$ katmanına bir izomorfizmadır. $E_3 = E_\infty$ sayfasında $0$ derecesinde $1$ ve $2$ katmanları, $1$ derecesinde $0$ ve $1$ katmanları vardır. Demek ki $H^0(C)$ ve $H^1(C)$'nin mertebesi $4$'tür. İkisi de devirlidir, ama sayfalar bunu söylemez.
:::

## Yakınsama

::: theorem thm:dbcx-convergence (Sınırlı filtrasyonlar) {lean="none: the statement uses the spectral sequence of a filtered complex in an abelian category, which Mathlib does not have"}
$C$, sınırlı bir filtrasyonu olan bir kompleks olsun. O zaman her $(p, q)$ konumunda $E_r^{p,q}$ sayfaları bütün büyük $r$'ler için aynıdır ve
$$ E_\infty^{p,q} \cong F^pH^{p+q}(C)/F^{p+1}H^{p+q}(C) . $$ {#eq:dbcx-limit}
Her $H^n(C)$'nin filtrasyonu sonludur. Demek ki $E_1^{p,q} = H^{p+q}(F^pC/F^{p+1}C) \Rightarrow H^{p+q}(C)$'dir ve bu, filtrelenmiş $C$ kompleksine göre doğaldır.
:::

::: proof
$n = p + q$ olsun. $F^tC^{n+1} = 0$ ve $F^sC^{n-1} = C^{n-1}$ olsun. $r > t - p$ için $Z_{r-1}^{p+1}$ ve $Z_r^p$'nin elemanları koçevrimdir. $r > p - s$ için $dZ_{r-1}^{p-r+1} = dC^{n-1} \cap F^pC$'dir. $Z$, $n$ dereceli koçevrimlerin modülü olsun ve $B = dC^{n-1}$ olsun. Bütün büyük $r$'ler için şunu elde ederiz:
$$ E_r^{p,q} = (Z \cap F^pC) \,/\, \big( (Z \cap F^{p+1}C) + (B \cap F^pC) \big) , $$ {#eq:dbcx-stable}
ve bu konumda $d_r = 0$'dır. Öte yandan $F^pH^n(C) = \big((Z \cap F^pC) + B\big)/B$'dir. Demek ki
$$ F^pH^n(C)/F^{p+1}H^n(C) = (Z \cap F^pC) \,/\, \big( (Z \cap F^pC) \cap ((Z \cap F^{p+1}C) + B) \big) . $$
$Z \cap F^{p+1}C \subseteq Z \cap F^pC$ olduğundan kesişim $(Z \cap F^{p+1}C) + (B \cap F^pC)$'dir. Bu, @eq:dbcx-stable içindeki paydadır. $C^n$'ninki sonlu olduğundan $H^n(C)$'nin filtrasyonu sonludur.
:::

$C^n$ sonsuz sayıda katmanın direkt toplamıysa filtrasyon sınırlı değildir. Sıradaki teorem yalnızca bir yanda sınır gerektirir.

::: theorem thm:dbcx-bounded-below (Alttan sınırlı tüketen filtrasyonlar) {lean="none: the statement uses the spectral sequence of a filtered complex in an abelian category, which Mathlib does not have"}
$C$'nin filtrasyonu tüketen ve alttan sınırlı olsun. Her $(p, q)$ konumunda, çıkan $d_r$ diferansiyelleri bütün büyük $r$'ler için $0$'dır ve $E_\infty^{p,q}$, $E_r^{p,q} \to E_{r+1}^{p,q}$ epimorfizmalarının kolimitidir. @eq:dbcx-limit izomorfizması geçerlidir. Her $n$ için $F^tH^n(C) = 0$ olan bir $t$ vardır ve $\bigcup_p F^pH^n(C) = H^n(C)$'dir.
:::

::: proof
Önceki gibi, $r > t - p$ için $Z_r^p$ ve $Z_{r-1}^{p+1}$'in elemanları koçevrimdir. Demek ki $E_r^p$ üzerinde $d_r = 0$'dır ve $E_r^p$, $Z \cap F^pC$'nin $(Z \cap F^{p+1}C) + dZ_{r-1}^{p-r+1}$'e göre bölüm modülüdür. Burada $dZ_{r-1}^{p-r+1} = d(F^{p-r+1}C^{n-1}) \cap F^pC$'dir. Bu alt modüller $r$ ile büyür ve filtrasyon tüketen olduğundan birleşimleri $B \cap F^pC$'dir. Demek ki kolimit @eq:dbcx-stable içindeki bölüm modülüdür ve son ispatın ikinci yarısı uygulanır. $F^tC^n = 0$ ise $F^tH^n(C) = 0$'dır. Her koçevrim bir $F^pC$'dedir, dolayısıyla $F^pH^n(C)$'ler $H^n(C)$'yi doldurur.
:::

Limit sayfasının tek bir toplam derecede sonsuz sayıda konumu olabilse de bu durumda da $E_1^{p,q} \Rightarrow H^{p+q}(C)$ yazarız.

::: proposition prop:dbcx-comparison (Filtrelenmiş komplekslerin karşılaştırılması) {lean="none: the statement uses the spectral sequence of a filtered complex in an abelian category, which Mathlib does not have"}
$f\colon C \to C'$, filtrasyonları tüketen ve alttan sınırlı olan filtrelenmiş komplekslerin bir morfizması olsun. $f$, bir $r \geq 0$ için $E_r$ üzerinde bir izomorfizma indüklüyorsa $f$ bir kuazi izomorfizmadır.
:::

::: proof
$E_r$ üzerindeki izomorfizma $d_r$ ile değişmelidir, dolayısıyla $f$ sonraki bütün sayfalar üzerinde ve $E_\infty$ kolimitleri üzerinde bir izomorfizmadır. @eq:dbcx-limit gereğince her $p$ ve $n$ için $F^pH^n/F^{p+1}H^n$ üzerinde bir izomorfizmadır. $F^tH^n(C) = F^tH^n(C') = 0$ olan bir $t$ seçin. Beş lemması (@thm:chcx-five) ve $p$ üzerinden azalan tümevarım gereğince $F^pH^n(C) \to F^pH^n(C')$ dönüşümü her $p \leq t$ için bir izomorfizmadır. $p$ üzerinden birleşim $H^n(C) \to H^n(C')$'dür.
:::

::: check chk:dbcx-filtered
1. @ex:dbcx-two-adic örneğinde $m = 1$ olsun. Hangi sayfalar $0$'dır?
2. @thm:dbcx-filtered teoreminin ispatı $F^{p+1}C$'nin bir alt kompleks olduğunu nerede kullanır?
3. Bir filtrasyonda $p \leq 0$ için $F^pC = C$ ve $p \geq 3$ için $F^pC = 0$'dır. Hangi $d_r$ diferansiyelleri sıfırdan farklı olabilir?
:::
