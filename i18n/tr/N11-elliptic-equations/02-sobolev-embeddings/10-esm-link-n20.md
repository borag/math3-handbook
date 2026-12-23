---
title: "Bağlantı: izoperimetrik eşitsizlik"
source: content/N11-elliptic-equations/02-sobolev-embeddings/10-esm-link-n20.md
source_hash: "5644a335"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İzoperimetrik eşitsizlik {#sec:esm-n20-link}

İsteğe bağlı olan bu kısım, bölümü N20 Geometrik Ölçü Teorisi'ne bağlar. Kitabın geri kalanı ona bağlı değildir.

@prop:esm-isoperimetric, $p = 1$ için Sobolev eşitsizliğini kümeler için bir eşitsizliğe çevirir. Geri dönüş yolu da işler ve sabit aynıdır. $\kappa$, sınırı pürüzsüz olan bütün sınırlı $E$ açık kümeleri için $|E|^{(n-1)/n} \le \kappa \, S(\partial E)$ olan bir sayı olsun. $u \ge 0$ bir test fonksiyonu olsun. (Genel bir test fonksiyonu için $|u|$'nun yumuşatmalarını kullanın, çünkü $|u|$'nun iki normu $u$'nunkilerle aynıdır.) Sard teoremi gereğince, hemen her $t > 0$ için $E_t = \{ u > t \}$ kümesinin sınırı pürüzsüzdür. N20'nin koalan formülü şunu söyler:
$$ \int_{\mathbb{R}^n} |\nabla u| \, dx = \int_0^\infty S(\partial E_t) \, dt . $$ {#eq:esm-coarea}
Demek ki $\kappa \lVert \nabla u \rVert_{L^1} \ge \int_0^\infty |E_t|^{(n-1)/n} \, dt$'dir. Son integral en az $\lVert u \rVert_{L^{n/(n-1)}}$'dir: $u = \int_0^\infty 1_{E_t} \, dt$ yazın ve bir integralin normunun en çok normların integrali olduğunu kullanın.

Demek ki fonksiyonlar için en iyi sabit, kümeler için en iyi sabittir. Bunun, @eq:esm-ball-quotient eşitliğindeki gibi, yuvara ait olması izoperimetrik eşitsizliktir. N20 onu sonlu çevreli bütün kümeler için ispatlar; bu, Lipschitz bölgelerini içeren bir sınıftır. Talenti'nin @eq:esm-best-constant için ispatı ondan başlar (@exr:esm-talenti).
