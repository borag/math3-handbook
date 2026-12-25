---
title: "İnjektif ve projektif kompleksler"
source: content/A10-homological-algebra/12-derived-categories/04-dcat-injectives.md
source_hash: "d0cdf681"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çatısız bir kategori

Yeterince injektif nesne varsa türetilmiş kategorinin bir parçası hiç kesir gerektirmez.

::: theorem thm:dcat-injectives (İnjektif nesnelerin kompleksleri)
$\mathcal{A}$'nın yeterince injektif nesnesi olsun ve $\mathsf{K}^+(\operatorname{Inj}\mathcal{A})$, $\mathsf{K}(\mathcal{A})$'nın, injektif nesnelerin alttan sınırlı komplekslerinden oluşan tam alt kategorisi olsun.

1. Her $X$ kompleksi ve $\mathsf{K}^+(\operatorname{Inj}\mathcal{A})$'daki her $I$ için $\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(X, I) \to \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(X, I)$ dönüşümü birebir örtendir.
2. $\mathsf{K}^+(\operatorname{Inj}\mathcal{A}) \to \mathsf{D}^+(\mathcal{A})$ funktörü üçgenlenmiş kategorilerin bir denkliğidir.
:::

::: proof
Madde 1, @lem:resl-acyclic-maps ile @prop:dcat-hom önermesidir. Dolayısıyla madde 2'deki funktör tam sadıktır. $\mathsf{D}^+(\mathcal{A})$'nın bir nesnesi, @eq:dcat-truncation gereğince, alttan sınırlı bir $X$ kompleksine izomorftur. @thm:resl-complex-injective gereğince $X$'ten, injektif nesnelerin alttan sınırlı bir kompleksine bir kuazi izomorfizma vardır. Dolayısıyla her nesne görüntüdeki bir nesneye izomorftur. $\mathsf{K}^+(\operatorname{Inj}\mathcal{A})$'daki bir morfizmanın konisinin terimleri injektiftir ve koni alttan sınırlıdır; dolayısıyla $\mathsf{K}^+(\operatorname{Inj}\mathcal{A})$ üçgenlenmiş bir alt kategoridir ve funktör, $Q$'nun kısıtlamasıdır.
:::

::: lean thm:dcat-injectives
:::

@fig:dcat-injectives teoremin içeriğini gösterir.

::: figure fig:dcat-injectives {fig=a10-dcat-injectives width=0.95}
Türetilmiş kategorinin üstündeki homotopi kategorisi. Her sütun, kuazi izomorfizmalarla birleştirilen komplekslerin bir sınıfıdır ve $Q$ onu tek bir nesne yapar. İnjektif nesnelerin komplekslerinin şeridi her sütunla, homotopi denkliği farkıyla, yalnız bir noktada kesişir.
:::

Özel olarak $\operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(X, Y)$, $\mathsf{D}^+(\mathcal{A})$'daki her $Y$ için bir kümedir. Ters bir funktör $X$'i bir $I_X$ injektif çözülümüne, bir morfizmayı da homotopi farkıyla biricik olan kaldırmasına gönderir. Demek ki Bölüm 3'ün karşılaştırma teoremi, “bir çözülüm alın” işleminin bir funktör olduğunu söyler. Ardından soldan tam bir $F$ funktörü uygular ve kohomoloji alırsak Bölüm 4'ün $R^iF$'lerini elde ederiz. Bölüm 13, $F(I_X)$ kompleksini kohomoloji alınmadan önce inceler.

::: example ex:dcat-rationals (Rasyonel sayılardan çıkan morfizmalar)
$I$, $\mathbb{Z}$'nin, $0$ ve $1$ derecelerindeki $\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$ injektif çözülümü olsun. Teorem gereğince $\operatorname{Hom}_{\mathsf{D}(\mathsf{Ab})}(\mathbb{Q}, \mathbb{Z}[1])$, $\mathbb{Q} \to I[1]$ morfizmalarının homotopi sınıflarının grubudur. Bunlar, $\mathbb{Q} \to \mathbb{Q}$'ya kaldırılanlara göre, bütün $\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$ homomorfizmalarıdır. Grup $0$ değildir (@prop:exto-ext-q-z). Sıfırdan farklı her eleman $I[1]$'e giden bir kompleks morfizmasıdır, ama komplekslerin sıfırdan farklı hiçbir $\mathbb{Q} \to \mathbb{Z}[1]$ morfizması yoktur.
:::

Dual ifade, bütün okları ters çevrilmiş olarak geçerlidir. $\mathcal{A}$'nın yeterince projektif nesnesi varsa projektif nesnelerin üstten sınırlı kompleksleri, $\mathsf{D}^-(\mathcal{A})$'ya denk olan üçgenlenmiş bir kategori oluşturur (@exr:dcat-projectives).

## Sonlu üreteçli modüller

Büyük modüllerin birçok kompleksinin kohomolojisi küçüktür. $\mathbb{Z}$'nin bir injektif çözülümü buna örnektir. Bütün modüllerle çalışmak mı daha iyidir, sonlu üreteçli olanlarla mı? Noether bir halka üzerinde iki seçim de aynı yanıtı verir.

::: proposition prop:dcat-finitely-generated (Küçük çözülümler) {lean="none: the proof is long and is left to a later pass"}
$R$ sol Noether olsun.

1. $X$, $i > m$ için $H^i(X) = 0$ olan bir $R$-modül kompleksi olsun ve bütün $H^i(X)$'ler sonlu üreteçli olsun. $i > m$ için $P^i = 0$ olan, sonlu üreteçli serbest modüllerin bir $P$ kompleksi ve bir $P \to X$ kuazi izomorfizması vardır.
2. $\mathsf{mod}_R$, sonlu üreteçli $R$-modüllerinin kategorisi olsun. $\mathsf{D}^b(\mathsf{mod}_R) \to \mathsf{D}^b(R)$ funktörü tam sadıktır. Görüntüsü, izomorfizma farkıyla, kohomolojisi sonlu üreteçli olan komplekslerden oluşur.
:::

::: proof
*Madde 1.* $X$ yerine $\tau^{\le m}X$ koyun. $P$'yi aşağıya doğru kurarız. $P_n$'nin $n, \dots, m$ derecelerindeki sonlu üreteçli serbest modüllerin bir kompleksi olduğunu ve $f\colon P_n \to X$'in $i > n$ için $H^i$ üzerinde bir izomorfizma, $H^n$ üzerinde ise örten olduğunu varsayalım. $P_{m+1} = 0$ ile başlarız. $f$'nin $C$ konisi için $i \geq n$ olduğunda $H^i(C) = 0$'dır. $H^{n-1}(C)$ modülü, $H^n(P_n)$'nin bir alt modülünün $H^{n-1}(X)$'in bir bölüm modülü ile bir genişlemesidir, dolayısıyla sonlu üreteçlidir. Sonlu üreteçli serbest bir $F$ modülü ve görüntüsü $H^{n-1}(C)$'yi üreten bir $F \to Z^{n-1}(C) \subseteq P_n^n \oplus X^{n-1}$ dönüşümü seçin. Onu $v \mapsto (p(v), x(v))$ diye yazın. Bunların koçevrim olması $dp = 0$ ve $fp + dx = 0$ demektir. $F$'yi, $F$ üzerinde $d = -p$ ve $f = x$ ile, yeni $P_{n-1}$ kompleksinin $n - 1$ derecesine koyun. O zaman $f$ bir morfizmadır. Konisinde $F$'nin elemanlarının kosınırları $(p(v), x(v))$'dir. Dolayısıyla koninin $i \geq n - 1$ derecelerinde kohomolojisi yoktur ve koşul $n - 1$ için geçerlidir. $P_n$'lerin birleşimi $P$'dir.

*Madde 2.* $X$ ve $Y$ sonlu üreteçli modüllerin sınırlı kompleksleri, $P \to X$ de madde 1'deki gibi olsun. @prop:dcat-hom ve @cor:resl-complex-projective gereğince iki kategoride de $X \to Y$ morfizmalarının grubu $\operatorname{Hom}_{\mathsf{K}}(P, Y)$'dir. Şimdi $X$, $\mathsf{D}^b(R)$'de kohomolojisi sonlu üreteçli olan bir kompleks, $P \to X$ de madde 1'deki gibi olsun. $i < n$ için $H^i(X) = 0$ ise $X \leftarrow P \to \tau^{\ge n}P$ kuazi izomorfizmalardır ve $\tau^{\ge n}P$ sonlu üreteçli modüllerin sınırlı bir kompleksidir.
:::

::: check chk:dcat-injectives
1. $I$ ve $J$ aynı nesnenin injektif çözülümleri olsun. @thm:dcat-injectives teoreminin hangi ifadesi bunlar arasında bir homotopi denkliği verir?
2. @thm:dcat-injectives ispatı alttan sınırlı bir $I$ kompleksi kullanır. Nerede?
3. $\mathbb{Q}/\mathbb{Z}$, $\mathsf{D}^b(\mathsf{mod}_{\mathbb{Z}}) \to \mathsf{D}^b(\mathbb{Z})$'nin görüntüsünde midir?
:::
