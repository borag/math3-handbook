---
title: Permütasyonlardan üreteçler
source: content/C9-cryptography/02-pseudorandomness/04-owfn-generators.md
source_hash: "c9a4d1b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek yönlü bir $f$ permütasyonu ve bir $b$ çekirdek biti, koyduğumuzdan bir bit fazlasını verir. $s$ tohumunu, $f(s)$ kelimesinin ardına $b(s)$ biti eklenmiş hâline gönderin. İlk $\lambda$ bit kusursuz biçimde düzgün dağılımlıdır, çünkü $f$ birebir örtendir. Son bit diğerleri tarafından belirlenir, ama verimli bir saldırgan onu hesaplayamaz. Bu yüzden kelimenin tamamı rastgele görünmelidir.

::: theorem thm:owfn-prg-permutation (Bir bit daha)
$f$ her $\lambda$ için $\{0, 1\}^\lambda$ üzerinde tek yönlü bir permütasyon, $b$ de $f$'nin bir çekirdek biti olsun. O zaman
$$ G(s) = f(s) \,\|\, b(s) $$
uzatması $\lambda + 1$ olan güvenli bir sözde rastgele üreteçtir.

Kesin biçimiyle: $G$'ye karşı her $\mathcal{D}$ ayırt edicisi için, @def:owfn-hard-core tanımındaki oyunda $\mathrm{Adv}(\mathcal{B}) = \mathrm{Adv}(\mathcal{D})$ olan bir $\mathcal{B}$ saldırganı vardır. Bu saldırgan $\mathcal{D}$'yi bir kez çalıştırır ve bir madenî para daha atar.
:::

::: proof
$\mathcal{B}$, $y = f(s)$'yi alır. $u \leftarrow \{0, 1\}$ çeker ve $\mathcal{D}$'yi $y \,\|\, u$ üzerinde çalıştırır. $\mathcal{D}$ 1 döndürürse $u$'yu, aksi hâlde $u \oplus 1$'i döndürür. Fikir şudur: bit doğru olduğunda $\mathcal{D}$ daha sık 1 der.

$p = \Pr[\mathcal{D}(f(s) \,\|\, b(s)) = 1]$ ve $\bar p = \Pr[\mathcal{D}(f(s) \,\|\, (b(s) \oplus 1)) = 1]$ olsun. $u$ biti, $s$'den bağımsız olarak, $\frac12$ olasılıkla doğrudur. Doğruysa $\mathcal{B}$, $\mathcal{D}$ 1 döndürdüğünde kazanır. Yanlışsa $\mathcal{B}$, $\mathcal{D}$ 0 döndürdüğünde kazanır. Bu yüzden şu geçerlidir:
$$ \Pr[\mathcal{B} \text{ kazanır}] = \tfrac12 p + \tfrac12 (1 - \bar p) = \tfrac12 + \tfrac12(p - \bar p) . $$
$f$ birebir örten olduğu için $f(s) \,\|\, u$ kelimesi $\{0, 1\}^{\lambda+1}$ üzerinde düzgün dağılımlıdır. Bu yüzden $\mathcal{D}$, düzgün dağılımlı bir kelimede $\frac12(p + \bar p)$ olasılıkla 1 döndürür ve düzgün dağılımlı bir $u'$ için şu geçerlidir:
$$ \Pr[\mathcal{D}(G(s)) = 1] - \Pr[\mathcal{D}(u') = 1] = p - \tfrac12(p + \bar p) = \tfrac12(p - \bar p) $$ {#eq:owfn-one-bit}
İki fark birbirine eşittir. $\mathcal{D}$ verimliyse $\mathcal{B}$ de verimlidir ve avantajı ihmal edilebilirdir.
:::

@thm:owfn-goldreich-levin gereğince her tek yönlü permütasyon böyle bir ikili verir: $g(x, r) = (f(x), r)$'yi ve $\langle x, r \rangle$ bitini kullanın.

Bir bitlik uzatma yeterlidir. @fig:owfn-stretch içindeki gibi, $G(s)$'nin ilk $\lambda$ bitini yeni bir gizli durum olarak saklayın, son biti çıktı olarak verin ve bunu tekrarlayın.

::: figure fig:owfn-stretch {fig=c9-owfn-stretch width=0.92}
Zincirin dört adımı. $G$ kutusu $\lambda$ bitlik bir durumu sonraki duruma ve bir çıktı bitine gönderir. Kutuların arasındaki durumlar gizli kalır.
:::

::: proposition prop:owfn-stretch (Bir bitten birçok bite)
$G$, uzatması $\lambda + 1$ olan güvenli bir sözde rastgele üreteç ve $\ell$, $\ell(\lambda) \ge 1$ olan bir polinom olsun. $s \in \{0, 1\}^\lambda$ için $s_0 = s$ diyelim ve $i = 1, \ldots, \ell(\lambda)$ için, $s_i \in \{0, 1\}^\lambda$ ve $z_i \in \{0, 1\}$ olmak üzere, $G(s_{i-1}) = s_i \,\|\, z_i$ yazalım. O zaman
$$ G^\ell(s) = z_1 z_2 \cdots z_\ell \,\|\, s_\ell $$ {#eq:owfn-stretch}
uzatması $\ell(\lambda) + \lambda$ olan güvenli bir sözde rastgele üreteçtir.

Kesin biçimiyle: $G^\ell$'ye karşı her $\mathcal{D}$ ayırt edicisi için, $G$'ye karşı $\mathrm{Adv}(\mathcal{B}) = \mathrm{Adv}(\mathcal{D})/\ell$ olan bir $\mathcal{B}$ ayırt edicisi vardır. Bu ayırt edici $\mathcal{D}$'yi bir kez, $G$'yi en çok $\ell - 1$ kez çalıştırır.
:::

İspatı @exr:owfn-stretch ister. $H_i$ hibriti $i$ hilesiz bit ve düzgün dağılımlı bir $s_i$ durumuyla başlar, sonra zinciri bu durumdan çalıştırır. Demek ki $H_0$, $G^\ell$'nin çıktısıdır, $H_\ell$ düzgün dağılımlıdır ve $H_{i-1}$'den $H_i$'ye bir adım, $G$'nin bir çıktısının yerine düzgün dağılımlı bir kelime koyar. $\ell > \lambda$ olduğunda son $s_\ell$ durumunu atabiliriz de. @prop:secd-indist-equivalence içindeki kural 2 gereğince $z_1 \cdots z_\ell$ kelimesi düzgün dağılımdan yine ayırt edilemez.

::: example ex:owfn-stretch-numbers (Uzun bir çıktının bedeli)
$2^{20}$ bit olan 128 KiB çıktıda kayıp $2^{20}$'dir. Belli bir süresi olan her ayırt edicinin $G$'ye karşı avantajının en çok $2^{-80}$ olduğunu varsayalım. O zaman $G^\ell$'ye karşı, süresi bundan $G$'nin $2^{20}$ çalıştırmasının maliyeti kadar kısa olan bir ayırt edicinin avantajı en çok $2^{-60}$'tır. Sınır uzunlukla üstel olarak değil, doğrusal olarak kötüleşir. Her $\ell$ polinomu için avantaj ihmal edilebilir kalır.
:::

::: pitfall pit:owfn-state (Gösterilen bir durum güvenliği bitirir)
$s_i$ durumu sonraki bütün bitleri belirler. Bir saldırgan $i$ numaralı adımda makinenin belleğini okursa, sonraki bütün çıktı kaybedilir. $f$, $G(s) = f(s) \,\|\, b(s)$ olan bir permütasyonsa ve bir program bir $s_i$ durumunu sonraki bitlerle birlikte yazarsa, saldırgan bu bitleri hesaplar. @eq:owfn-stretch içindeki son durum yalnızca ondan hiçbir şey hesaplanmadığı için gösterilebilir.
:::

::: check chk:owfn-generators
1. @thm:owfn-prg-permutation ispatı, $f$'nin birebir örten olduğunu nerede kullanır?
2. $G$'nin uzatması $\lambda + 1$'dir ve $\lambda$ bitlik bir tohumdan, son durum dahil, $3\lambda$ bit gerekiyor. Zincirin kaç adımı vardır ve kayıp nedir?
3. $G$ güvenli bir sözde rastgele üreteç olsun. Her biti tersine çeviren $s \mapsto G(s) \oplus 1^{\ell(\lambda)}$ fonksiyonu da güvenli bir üreteç midir?
:::
