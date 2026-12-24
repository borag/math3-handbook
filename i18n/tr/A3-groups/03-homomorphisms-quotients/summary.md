---
title: Özet
source: content/A3-groups/03-homomorphisms-quotients/summary.md
source_hash: "82adce9d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Homomorfizma, $\varphi(ab) = \varphi(a)\varphi(b)$ koşulunu sağlayan bir fonksiyondur (@def:hom-homomorphism). $e$'yi $e$'ye, tersleri terslere gönderir. Örnekler $\det$, $\operatorname{sgn}$, $\exp$, $n$ modülünde indirgeme ve $k \mapsto g^k$ fonksiyonlarıdır.
- Bir homomorfizmanın çekirdeği ve görüntüsü alt gruptur. $\varphi$'nin lifleri çekirdeğin yan kümeleridir. Bu yüzden $\varphi$, ancak ve ancak çekirdeği $\{e\}$ ise birebirdir ve sonlu $G$ için $|G| = |\ker \varphi| \cdot |\operatorname{im} \varphi|$ olur.
- Otomorfizma, $G$'nin kendisiyle olan bir izomorfizmasıdır ve $\operatorname{Aut}(\mathbb{Z}/n) \cong U(n)$ olur. $c_g(x) = gxg^{-1}$ eşlemesi bir otomorfizmadır ve $g \mapsto c_g$ bir homomorfizmadır. Çekirdeği $Z(G)$ merkezidir, görüntüsü $\operatorname{Inn}(G)$'dir.
- Bir $N$ alt grubu, her $g$ için $gNg^{-1} = N$ ise ya da sol ve sağ yan kümeleri aynıysa normaldir. Çekirdekler, merkezler ve indeksi 2 olan alt gruplar normaldir. Normal bir alt grubun normal alt grubu normal olmak zorunda değildir. Üreteçleri test etmek yeter (@alg:hom-normal-test).
- Normal bir $N$ alt grubu için yan kümeler, $(aN)(bN) = abN$ kuralıyla bölüm grubunu oluşturur ve bu kural yalnızca $N$ normal olduğunda iyi tanımlıdır. Normal alt gruplar tam olarak çekirdeklerdir.
- Birinci izomorfizma teoremi: $G/\ker \varphi \cong \operatorname{im} \varphi$ (@thm:hom-first-isomorphism). Böylece $\mathbb{R}/\mathbb{Z}$ çember grubudur, $\mathrm{GL}_n(\mathbb{R})/\mathrm{SL}_n(\mathbb{R}) \cong \mathbb{R}^{\times}$ olur, $S_n/A_n$'nin mertebesi 2'dir ve her devirli grup $\mathbb{Z}$ ya da $\mathbb{Z}/m$'dir.
- İkinci teorem: $HN/N \cong H/(H \cap N)$, dolayısıyla $S_4/V \cong S_3$. Üçüncü teorem: $(G/K)/(N/K) \cong G/N$. Karşılık: $G/N$'nin alt grupları, $G$'nin $N$'yi içeren alt gruplarına karşılık gelir. Kapsama, indeks ve normallik korunur.
- Komütatör alt grubu $G'$, $[a, b] = aba^{-1}b^{-1}$ komütatörleriyle üretilir. Normaldir, $G/N$ ancak ve ancak $G' \subseteq N$ ise değişmelidir ve $G/G'$ en büyük değişmeli bölümdür.
- A2'deki bölüm uzayları, bir vektör uzayının toplamsal grubunun bölüm gruplarıdır ve skalerler korunur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\ker \varphi$ | bir homomorfizmanın çekirdeği | @sec:hom-homomorphisms |
| $\operatorname{im} \varphi$ | bir homomorfizmanın görüntüsü | @sec:hom-homomorphisms |
| $\operatorname{Aut}(G)$ | $G$'nin otomorfizmaları | @sec:hom-automorphisms |
| $c_g$ | $g$ ile eşleme, $x \mapsto g x g^{-1}$ dönüşümü | @sec:hom-automorphisms |
| $\operatorname{Inn}(G)$ | $G$'nin iç otomorfizmaları | @sec:hom-automorphisms |
| $Z(G)$ | $G$'nin merkezi | @sec:hom-automorphisms |
| $N \trianglelefteq G$ | $N$, $G$'nin normal alt grubudur | @sec:hom-normal |
| $G/N$ | $G$'nin normal bir $N$ alt grubuna göre bölüm grubu | @sec:hom-quotients |
| $[a, b]$ | $a b a^{-1} b^{-1}$ komütatörü | @sec:hom-abelianization |
| $G'$ | $G$'nin komütatör alt grubu | @sec:hom-abelianization |
