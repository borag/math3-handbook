---
title: "Bölgeler üzerinde Sobolev uzayları"
source: content/N12-spectral-theory/06-quadratic-forms/09-qfrm-n11-link.md
source_hash: "4656254b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## N11'de aynı uzaylar {#sec:qfrm-link-n11 link=N11}

N11, $H_0^1(U)$'yu $C_c^\infty(U)$'nun $H^1(U)$'daki kapanışı olarak tanımlar (@def:esb-sobolev-space). $0$ ile genişletme bir test fonksiyonunun normunu korur, dolayısıyla $Q_U = H_0^1(U)$'dur ve @prop:esb-energy-space gereğince bu, N9'un enerji uzayıdır. Bir Lipschitz bölgesinde @thm:esb-trace-kernel onu, izi $0$ olan $u \in H^1(U)$'ların kümesi olarak betimler. $p = 2$ için @prop:esb-zero-rules önermesinin 2. ve 3. maddeleri, @lem:qfrm-lattice lemmasının 1. ve 3. maddelerinin üyelik iddialarını içerir. Büyük bir $B$ yuvarı için $U \cap B$'ye uygulanan @prop:esb-zero-boundary, 2. maddenin ikinci iddiasını içerir. Bölüm bu olguları yeniden ispatlar, çünkü N11, N12'nin kapanışının dışındadır.

Sınırlı $U$ için N11, $H_0^1(U)$'da $-\Delta u = f$'yi Lax ve Milgram teoremiyle çözer (@thm:ewk-existence teoreminin 2. maddesi). Bu zayıf çözüm $u = (-\Delta_U)^{-1} f$'dir. $U$ sınırlı ise ve sınırı $C^2$ sınıfındansa @thm:edq-boundary, $u \in H^2(U)$ verir, dolayısıyla şu geçerlidir:
$$ D(-\Delta_U) = H^2(U) \cap H_0^1(U) , $$
ve @eq:edq-global gereğince grafik normu $H^2(U)$'nun normuna denktir. Aynısı dışbükey $U$ için de geçerlidir (@thm:edq-convex). Bir iç köşede bu bozulur: @prop:edq-corner, @sec:qfrm-opening kısmının fonksiyonunu ele alır ve @ex:edq-l-shape bizim L biçimli bölgemizdir.

N11, @lem:qfrm-compact-embedding lemmasını Rellich-Kondrachov teoremi olarak (@thm:esm-rellich-kondrachov), Lipschitz bölgelerinde $H^1(U)$ için de ispatlar. Neumann ve Robin problemlerini @sec:qfrm-extensions kısmının formlarıyla işler (@thm:ewk-neumann, @prop:ewk-robin) ve sonlu elemanların hatasını sınırlar (@thm:ewk-fem).

N11 Bölüm 8, @thm:qfrm-dirichlet-compact teoremini sürdürür. @thm:eei-spectrum min-maks formülünü verir. @cor:eei-monotone sonucunun, sınırlı kümeler üzerinde her $\lambda_k$ için ifade edilen 3. maddesi, sınırlı kümeler için @prop:qfrm-domain-inclusion önermesinin eşitsizliğini içerir. Sınırı pürüzsüz olan sınırlı bağlantılı bir bölgede @thm:eei-principal, birinci özdeğerin basit olduğunu ve pozitif bir özfonksiyonunun bulunduğunu verir. Faber ve Krahn eşitsizliği (@eq:eei-faber-krahn) gereğince, alanı $3$ olan L biçimli bölge için $\lambda_1 \ge 18.168 / 3 = 6.056$'dır.

::: check chk:qfrm-link-n11
1. $0$ ile genişletmenin, N11'in $H_0^1(U)$ uzayını $Q_U$ üzerine izometrik olarak götürdüğünü gösterin.
2. $(0, 1)^2$ karesi dışbükeydir. @thm:edq-convex gereğince, karenin hangi $u \in H_0^1$ fonksiyonları $-\Delta_U$'nun tanım kümesindedir?
:::
