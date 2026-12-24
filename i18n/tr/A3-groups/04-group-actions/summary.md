---
title: Özet
source: content/A3-groups/04-group-actions/summary.md
source_hash: "1e0e403a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $G$ grubunun bir $X$ kümesi üzerindeki etkisi, $e \cdot x = x$ ve $g \cdot (h \cdot x) = (gh) \cdot x$ koşullarını sağlayan bir $g \cdot x$ kuralıdır (@def:act-action). Bir etki, bir $G \to S_X$ homomorfizmasıyla aynı şeydir ve bu homomorfizma birebir olduğunda etki sadıktır.
- $G \cdot x$ yörüngeleri $X$ kümesinin bir bölüntüsünü oluşturur. $G_x$ sabitleyeni bir alt gruptur ve $G_{g \cdot x} = g G_x g^{-1}$ olur. Tek yörüngeli bir etki geçişlidir.
- Yörünge-sabitleyen teoremi: $|G \cdot x| = [G : G_x]$, dolayısıyla $|G| = |G \cdot x| \cdot |G_x|$ olur (@thm:act-orbit-stabilizer). Küpün $6 \cdot 4 = 24$ dönmesi vardır ve bu dönmeler dört köşegen üzerinde $S_4$ olarak etki eder.
- Cayley teoremi: mertebesi $n$ olan her grup, kendi üzerindeki soldan çarpma etkisi aracılığıyla $S_n$ grubunun bir alt grubudur. İndeksi $n$ olan bir alt grubun yan kümeleri üzerindeki etki, $S_n$ grubuna bir homomorfizma verir. Bu yüzden indeksi $|G|$ sayısını bölen en küçük asal olan bir alt grup normaldir.
- Eşleme etkisinde yörüngeler eşlenik sınıflarıdır ve $|\operatorname{cl}(x)| = [G : C_G(x)]$ olur. Bir $H$ alt grubunun $[G : N_G(H)]$ tane eşleniği vardır. Sınıf denklemi $|G| = |Z(G)| + \sum [G : C_G(x_i)]$ biçimindedir.
- $X$ üzerinde etki eden bir $p$-grubu için $|X| \equiv |X^P| \pmod p$ olur. Bu yüzden $\{e\}$'den farklı bir $p$-grubunun merkezi de $\{e\}$'den farklıdır ve mertebesi $p^2$ olan her grup değişmelidir.
- Burnside lemması: yörünge sayısı, sabit nokta sayılarının ortalamasıdır (@thm:act-burnside). Bu lemma, 2'ye 2'lik bir ızgaranın 6 boyanışını, iki renkten altı boncuklu 14 kolyeyi ve bir küpün yüzlerinin iki renkle 10 boyanışını sayar.
- Cauchy teoremi: bir $p$ asalı $|G|$ sayısını bölüyorsa, $G$ grubunda mertebesi $p$ olan bir eleman vardır (@thm:act-cauchy). İspatta $\mathbb{Z}/p$ grubu, çarpımı $e$ olan $p$-demetlerini döndürür.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $G \cdot x$ | $x$'in yörüngesi | @sec:act-orbits |
| $G_x$ | $x$'in sabitleyeni | @sec:act-orbits |
| $X^g$ | $g$'nin sabit bıraktığı noktalar | @sec:act-orbits |
| $X^G$ | $G$'nin her elemanının sabit bıraktığı noktalar | @sec:act-orbits |
| $\operatorname{cl}(x)$ | $x$'in eşlenik sınıfı | @sec:act-class-equation |
| $C_G(x)$ | $x$'in merkezleyeni | @sec:act-class-equation |
| $N_G(H)$ | $H$ alt grubunun normalleyeni | @sec:act-class-equation |
