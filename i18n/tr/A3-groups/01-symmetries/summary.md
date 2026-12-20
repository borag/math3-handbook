---
title: Özet
source: content/A3-groups/01-symmetries/summary.md
source_hash: "d303375e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir şeklin simetrisi, uzaklıkları koruyan ve şekli kendi üzerine gönderen bir düzlem dönüşümüdür. Bir karenin 8, bir eşkenar üçgenin 6, bir kar tanesinin 12 simetrisi vardır. İki simetrinin bileşkesi de bir simetridir ve Cayley tablosu bütün çarpımları gösterir.
- Grup, birleşme özelliği olan, birim elemanı ve tersleri bulunan bir işlemle birlikte bir kümedir (@def:grp-group). Birim eleman ve tersler tektir, sadeleştirme geçerlidir, $(ab)^{-1} = b^{-1}a^{-1}$ olur ve istenen sayıda çarpandan oluşan bir çarpım için parantez gerekmez. Bütün $a$ ve $b$ için $ab = ba$ ise grup değişmelidir.
- Örnekler arasında toplama altında tam sayılar, $\mathbb{Z}/n$ ve mertebesi $\varphi(n)$ olan tersinir elemanlar grubu $U(n)$ vardır. Diğerleri, içinde $\mathrm{SL}_n$ ve $\mathrm{O}(n)$ bulunan $\mathrm{GL}_n(F)$, çember grubu, birim kökler ve Klein dörtlü grubudur.
- Dihedral grup $D_n$'nin $r^k$ ve $r^k s$ biçiminde $2n$ elemanı vardır (@thm:grp-dihedral-elements). Bu elemanlar için $r^n = s^2 = e$ ve $srs = r^{-1}$ olur. Elemanları $O(2)$ içindeki matrislerdir.
- Simetrik grup $S_n$'nin $n!$ elemanı vardır. Permütasyonlar sağdan sola bileşkelenir ve ayrık devirlerin çarpımı olarak yazılır. Permütasyon matrisleri $\mathrm{GL}_n$ içinde $S_n$'nin bir kopyasını oluşturur. Bir program, birkaç permütasyonun bütün çarpımlarını @alg:grp-closure algoritmasıyla bulur.
- $g$'nin mertebesi, $g^n = e$ olan en küçük $n \geq 1$ sayısıdır. O zaman ancak ve ancak $n \mid k$ ise $g^k = e$ olur, $g^k$'nin mertebesi $n/\gcd(n, k)$'dır ve bir permütasyonun mertebesi devir uzunluklarının en küçük ortak katıdır (@alg:grp-order).
- İzomorfizma, $\varphi(ab) = \varphi(a)\varphi(b)$ koşulunu sağlayan birebir örten bir fonksiyondur, yani tablonun bir yeniden adlandırılmasıdır. İzomorf gruplar aynı mertebeye sahiptir, ikisi de değişmelidir ya da ikisi de değildir ve her mertebeden aynı sayıda elemana sahiptir. $D_3 \cong S_3$ ve $U(5) \cong \mathbb{Z}/4$ doğrudur ama $U(8) \not\cong \mathbb{Z}/4$.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $e$ | bir grubun birim elemanı | @sec:grp-axioms |
| $\lvert G \rvert$ | bir grubun mertebesi | @sec:grp-axioms |
| $\mathbb{Z}/n$ | toplama altında $n$ modülünde tam sayılar | @sec:grp-examples |
| $U(n)$ | çarpma altında $n$ modülünde tersinir elemanlar, tersinir elemanlar grubu | @sec:grp-examples |
| $\mathrm{GL}_n(F)$ | bir $F$ cismi üzerinde tersinir $n \times n$ matrisler, genel doğrusal grup | @sec:grp-examples |
| $\mathrm{SL}_n(F)$ | bir $F$ cismi üzerinde determinantı 1 olan $n \times n$ matrisler | @sec:grp-examples |
| $\mathrm{O}(n)$ | ortogonal $n \times n$ gerçek matrisler, ortogonal grup | @sec:grp-examples |
| $\mathbb{T}$ | modülü 1 olan karmaşık sayıların çember grubu | @sec:grp-examples |
| $V_4$ | Klein dörtlü grubu | @sec:grp-examples |
| $D_n$ | mertebesi $2n$ olan dihedral grup, düzgün $n$-genin simetrileri | @sec:grp-dihedral |
| $S_n$ | $n$ nokta üzerindeki simetrik grup | @sec:grp-permutations |
| $(a_1\ a_2\ \dots\ a_k)$ | bir devir | @sec:grp-permutations |
| $\operatorname{ord}(g)$ | bir elemanın mertebesi | @sec:grp-order |
| $G \cong H$ | $G$ ve $H$ izomorftur | @sec:grp-isomorphic |
