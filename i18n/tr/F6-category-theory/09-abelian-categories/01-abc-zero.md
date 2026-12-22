---
title: "Sıfır nesneleri ve sıfır morfizmaları"
source: content/F6-category-theory/09-abelian-categories/01-abc-zero.md
source_hash: "2f294454"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım sıfır nesnesini, yani hem başlangıç hem son nesne olan bir nesneyi tanımlar. Bir sıfır nesnesi, herhangi iki nesne arasında bir sıfır morfizması verir. Noktalı kümelerin, grupların ve modüllerin sıfır nesneleri vardır, kümelerin yoktur.

## Sıfır nesneleri

$\mathsf{Ab}$'de $0$ aşikâr grubundan her $A$ grubuna tek bir homomorfizma vardır: $0 \mapsto 0$ dönüşümü. Her $A$ grubundan ona da tek bir homomorfizma vardır: her elemanı $0$'a gönderen dönüşüm. Demek ki $0$ hem bir [[initial-object|başlangıç nesnesi]] hem bir [[terminal-object|son nesnedir]] (@def:lim-terminal). $\mathsf{Set}$'te bu iki rolü iki ayrı nesne üstlenir: boş küme başlangıç nesnesidir, tek elemanlı bir küme son nesnedir.

::: definition def:abc-zero (Sıfır nesnesi ve sıfır morfizması)
$\mathcal{C}$ bir kategori olsun. $\mathcal{C}$'nin bir **sıfır nesnesi** (zero object), hem başlangıç hem son nesne olan bir $0$ nesnesidir. $\mathcal{C}$'nin bir $0$ sıfır nesnesi varsa, $X$ ve $Y$ nesneleri için $0_{X, Y} \colon X \to Y$ **sıfır morfizması** (zero morphism), tek $X \to 0$ morfizması ile tek $0 \to Y$ morfizmasının $X \to 0 \to Y$ bileşkesidir.
:::

::: lean def:abc-zero
:::

$X$ ve $Y$ belli olduğunda $0_{X, Y}$ yerine $0$ yazarız. İki sıfır nesnesi $0$ ve $0'$, ikisi de başlangıç nesnesi olduğundan, tek bir $u \colon 0 \to 0'$ izomorfizmasıyla izomorftur. $X \to 0' \to Y$ bileşkesi $X \to 0 \xrightarrow{u} 0' \to Y$'dir, çünkü $0'$'ne gelen ve $0'$'nden çıkan morfizmalar tektir. Bu da $X \to 0 \to Y$'dir, dolayısıyla sıfır morfizması sıfır nesnesinin seçimine bağlı değildir. $f \colon Y \to Z$ ve $g \colon W \to X$ morfizmaları için şunlar geçerlidir:
$$ f \circ 0_{X, Y} = 0_{X, Z} , \qquad 0_{X, Y} \circ g = 0_{W, Y} . $$
Gerçekten $f \circ 0_{X, Y}$, $X \to 0 \to Y \to Z$'dir ve $0 \to Y \to Z$, tek $0 \to Z$ morfizmasıdır. İkinci eşitlik bunun düalidir. Demek ki iki yandan herhangi birinde bir sıfır morfizması bulunan bir bileşke, bir sıfır morfizmasıdır.

Üç örnek verelim.

1. *Noktalı kümeler.* $(X, x_0)$ noktalı kümelerinin ve taban noktalarını koruyan fonksiyonların $\mathsf{Set}_\ast$ kategorisinde, tek elemanlı bir $\{\ast\}$ kümesi bir sıfır nesnesidir. Bir $\{\ast\} \to (X, x_0)$ fonksiyonu $\ast$'ı $x_0$'a göndermek zorundadır. $(X, x_0) \to (Y, y_0)$ sıfır morfizması, değeri $y_0$ olan sabit fonksiyondur.
2. *Modüller.* $\mathsf{Ab}$'de, $\mathsf{Mod}_R$'de ve $\mathsf{Vect}_K$'de $\{0\}$ sıfır modülü bir sıfır nesnesidir ve sıfır morfizması $x \mapsto 0$ dönüşümüdür. Matrislerin $\mathrm{Mat}_K$ kategorisinde (@def:cat-matrices) $0$ nesnesi bir sıfır nesnesidir ve $m \to n$ sıfır morfizması, $n \times m$ sıfır matrisidir.
3. *Gruplar.* $\mathsf{Grp}$'de $\{e\}$ aşikâr grubu bir sıfır nesnesidir ve $G \to H$ sıfır morfizması $g \mapsto e$ aşikâr homomorfizmasıdır. Aynısı birimsiz halkalar kategorisinde de geçerlidir. Birimli halkalar kategorisinde sıfır halkası son nesnedir ama başlangıç nesnesi değildir, çünkü başlangıç nesnesi $\mathbb{Z}$'dir.

$\mathsf{Set}$ ve $\mathsf{Top}$ kategorilerinin sıfır nesnesi yoktur. Bir $Z$ sıfır nesnesi başlangıç nesnesi olurdu, dolayısıyla $Z$ boş olurdu; son nesne de olurdu, dolayısıyla $Z$'nin tek bir noktası olurdu. Kısmi sıralı kümeler başka örnekler verir: bir kısmi sıralı kümenin, ancak ve ancak aynı zamanda en büyük elemanı da olan bir en küçük elemanı varsa, yani ancak ve ancak tek bir elemanı varsa bir sıfır nesnesi vardır.

## Sıfırlanan morfizmalar

Bir sıfır morfizması, bir morfizmanın “sıfır olduğunu” elemansız söylememizi sağlar. Değişmeli grupların bir $f \colon A \to B$ homomorfizması bir $K$ alt grubu üzerinde, ancak ve ancak $k \colon K \to A$ içermesi için $f \circ k = 0$ ise sıfır olur. $f$'nin çekirdeği böyle en büyük alt gruptur. @sec:abc-kernels bunu, sıfır morfizmaları olan her kategoride çekirdeğin tanımına dönüştürür; noktalı kümeler arasındaki bir fonksiyonun çekirdeği de taban noktasının ters görüntüsüdür.

Bir kategorinin, sıfır nesnesi olmadan da sıfır morfizmaları olabilir. Bütün $X$ ve $Y$'ler için, yukarıdaki iki eşitliği sağlayan bir $0_{X, Y}$ morfizması seçmek yeter. Mathlib sıfır morfizması kavramı olarak bunu alır. Bu bölümde sıfır morfizmaları olan bütün kategorilerin bir sıfır nesnesi vardır ve sıfır morfizmaları @def:abc-zero tanımındakilerdir.

::: check chk:abc-zero
1. $\mathsf{Set}_\ast$'da $(\{a, b\}, a)$'dan $(\{c, d\}, d)$'ye sıfır morfizmasını betimleyin.
2. Cisimler kategorisinin bir sıfır nesnesi var mıdır?
3. $0$, $\mathcal{C}$'nin bir sıfır nesnesi olsun. $1_0$'ın $0 \to 0$ sıfır morfizması olduğunu ve $1_X = 0_{X, X}$ eşitliğinin yalnızca $X$ bir sıfır nesnesi ise geçerli olduğunu gösterin.
:::
