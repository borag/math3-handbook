---
title: Direkt ve yarı direkt çarpımlar
source: content/A3-groups/07-products/index.md
source_hash: "395daf86"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mertebesi 3 olan bir $r$ dönmesi için bir ok üçgeni çizin ve yanına ikinci bir üçgen çizin. Birinci üçgenin her köşesini ikinci üçgenin bir köşesine, mertebesi 2 olan bir $s$ elemanı için bir telle birleştirin. İki üçgenin okları da aynı yöne dönüyorsa, @fig:sdp-opening içindeki resmin solundaki gibi, $s$ elemanı $r$ ile değişmelidir ve çizge $\mathbb{Z}/3 \times \mathbb{Z}/2 \cong \mathbb{Z}/6$ grubunun Cayley çizgesidir. İkinci üçgenin okları ters yöne dönüyorsa, sağdaki gibi, bir telden geçmek dönmeyi tersine çevirir: $s r s^{-1} = r^{-1}$. Bu çizge $S_3$ grubunun Cayley çizgesidir. İki grup da aynı iki parçadan, $\mathbb{Z}/3$ ve $\mathbb{Z}/2$ parçalarından kurulmuştur. Aralarındaki tek fark, ikinci parçanın birinciye nasıl etki ettiğidir.

::: figure fig:sdp-opening {fig=a3-sdp-opening width=0.85}
$r$ üreteci düz çizgiyle, $s$ üreteci kesikli çizgiyle gösterilen iki Cayley çizgesi. Sol: iki üçgenin de aynı yöne döndüğü $\mathbb{Z}/3 \times \mathbb{Z}/2$. Sağ: $s r s^{-1} = r^{-1}$ olduğu için dış üçgenin ters yöne döndüğü $S_3 \cong \mathbb{Z}/3 \rtimes \mathbb{Z}/2$.
:::

Bu bölüm resmi kesinleştirir. Direkt çarpım iki grubu, birbirini etkilemeyecek biçimde yan yana koyar. Yarı direkt çarpım ise bir grubun diğeri üzerinde otomorfizmalarla etki etmesine izin verir; $s$ elemanının $\langle r \rangle$ üzerinde tersini alarak etki etmesi gibi. Verilen bir grubun içinde ikisini de bir normal alt grup ve bir tümleyen ile tanırız. Sonra hangi etkilerin aynı grubu verdiğini sorarız ve $p < q$ asal sayıları için $pq$ mertebeli grupları sınıflandırırız. Her grubun bu yolla kurulduğu doğru değildir: $\mathbb{Z}/4$ ve kuaterniyon grubu $Q_8$ daha küçük alt grupların çarpımı değildir ve genişleme problemine götürür. Bölüm, her boyuttaki bir küpün simetrilerini ve Rubik küpünün konumlarını anlatan çelenk çarpım ile sona erer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir direkt çarpımda hesap yapmak, bir elemanın mertebesini bulmak ve $\mathbb{Z}/m \times \mathbb{Z}/n$ grubunun devirli olup olmadığına karar vermek;
- bir grubu iki normal alt grubun iç direkt çarpımı olarak tanımak;
- $N \rtimes_\varphi H$ yarı direkt çarpımında çarpma yapmak ve bir normal alt grup ile bir tümleyenden yola çıkarak yarı direkt çarpımı tanımak;
- $D_n$, $S_n$, $\mathbb{Z}/p$ üzerindeki afin grubu ve düzlemin izometrilerini yarı direkt çarpım olarak yazmak;
- iki etkinin ne zaman izomorf çarpımlar verdiğine karar vermek ve $pq$ mertebeli grupları listelemek;
- bir genişlemenin parçalanıp parçalanmadığına karar vermek ve Schur-Zassenhaus teoremini ifade etmek;
- bir çelenk çarpımda hesap yapmak ve onu küpün simetrilerini ve Rubik küpünün konumlarını anlatmak için kullanmak.

## Ön koşullar

F1'den Çin kalan teoremi (@thm:chinese-remainder) ve Euler fonksiyonu (@def:euler-phi) gerekir. A1'den [[orthogonal-matrix|ortogonal matrisler]] (@def:orthogonal-matrix) gerekir. Bölüm 1-6'dan [[dihedral-group|dihedral gruplar]], $U(n)$ grupları, [[normal-subgroup|normal alt gruplar]] ve [[quotient-group|bölüm grupları]], [[automorphism|otomorfizmalar]] ve birinci izomorfizma teoremi, Cauchy teoremi, Sylow teoremleri ve bir permütasyonun işareti gerekir.
