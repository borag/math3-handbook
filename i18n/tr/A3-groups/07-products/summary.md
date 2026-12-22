---
title: Özet
source: content/A3-groups/07-products/summary.md
source_hash: "39e87495"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $G \times H$ direkt çarpımı ikilileri bileşen bileşen çarpar ve $(g, h)$ elemanının mertebesi $\operatorname{lcm}(|g|, |h|)$ olur (@prop:sdp-order-lcm). $\gcd(m, n) = 1$ için $\mathbb{Z}/mn \cong \mathbb{Z}/m \times \mathbb{Z}/n$ (@thm:sdp-crt) ve $U(mn) \cong U(m) \times U(n)$ (@cor:sdp-units-crt) bağıntıları geçerlidir.
- Bir grup, $H \cap K = \{e\}$ ve $HK = G$ olan $H$ ve $K$ normal alt gruplarının iç direkt çarpımı ise $G \cong H \times K$ olur (@thm:sdp-internal-direct). Örneğin $D_6 \cong S_3 \times \mathbb{Z}/2$ (@prop:sdp-hexagon).
- Bir $\varphi \colon H \to \operatorname{Aut}(N)$ etkisi, $(n_1, h_1)(n_2, h_2) = (n_1 \varphi_{h_1}(n_2), h_1 h_2)$ ile tanımlı $N \rtimes_\varphi H$ yarı direkt çarpımını verir (@thm:sdp-semidirect-group). $N$ normal alt grubu ve $H$ tümleyeni olan bir grup, $H$'nin eşlemeyle etki ettiği $N \rtimes H$ grubudur (@thm:sdp-internal-semidirect).
- Örnekler: $D_n \cong \mathbb{Z}/n \rtimes \mathbb{Z}/2$ (@prop:sdp-dihedral), $S_n \cong A_n \rtimes \mathbb{Z}/2$, $\mathbb{Z}/p \rtimes U(p)$ afin grubu ve düzlemin izometrileri olan $\mathbb{R}^2 \rtimes \mathrm{O}(2)$.
- $N$ ve $H$'nin otomorfizmalarıyla birbirine bağlanan bükmeler, izomorf çarpımlar verir (@prop:sdp-isomorphic-twists). $p < q$ asalları için, $p \nmid q - 1$ olduğunda mertebesi $pq$ olan tek bir grup, $p \mid q - 1$ olduğunda iki grup vardır (@prop:sdp-order-pq).
- $N$'nin $Q$ ile bir genişlemesi, $N \trianglelefteq G$ ve $G/N \cong Q$ olan bir $G$ grubudur. $N$'nin bir tümleyeni varsa genişleme parçalanır (@def:sdp-split). $\mathbb{Z}/4$ ve $Q_8$ parçalanmaz (@prop:sdp-q8-non-split). Mertebesi indeksiyle aralarında asal olan bir normal alt grubun her zaman bir tümleyeni vardır (@thm:sdp-schur-zassenhaus).
- $G \wr H = G^n \rtimes H$ çelenk çarpımı, $H \leq S_n$ grubunun $G$'nin $n$ kopyasını karıştırmasını sağlar (@def:sdp-wreath). $[-1, 1]^n$ küpünün simetrileri, mertebesi $2^n n!$ olan $\mathbb{Z}/2 \wr S_n$ grubunu oluşturur (@prop:sdp-hyperoctahedral-order). Rubik küpünün grubu, $(\mathbb{Z}/3 \wr S_8) \times (\mathbb{Z}/2 \wr S_{12})$ grubunun, üç değişmez ile ayrılan indeksi 12 olan alt grubudur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $N \rtimes_\varphi H$ | $N$ ve $H$'nin $\varphi$ etkisiyle yarı direkt çarpımı | @sec:sdp-semidirect |
| $G \wr H$ | $G$'nin bir $H$ permütasyon grubuyla çelenk çarpımı | @sec:sdp-wreath |
