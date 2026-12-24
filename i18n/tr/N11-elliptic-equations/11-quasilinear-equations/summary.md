---
title: "Özet"
source: content/N11-elliptic-equations/11-quasilinear-equations/summary.md
source_hash: "2fe4dbc7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\operatorname{div} \frac{\nabla u}{W} = 0$ ise $u$'nun grafiği bir sabun zarıdır (@def:eql-minimal-surface). Yarıçapları $1$ ve $R$ olan iki halka arasında, $\operatorname{arcosh} R$'ye varan her yükseklik için yalnız bir radyal zar vardır (@ex:eql-catenoid).
- $Qu = - \sum a_{ij}(\nabla u) \, \partial_{ij} u$ için iki çözümün farkı doğrusal bir denklemi çözer. Demek ki çözümler karşılaştırılabilir, Dirichlet probleminin en çok bir çözümü vardır ve $\min g \le u \le \max g$'dir (@thm:eql-comparison, @cor:eql-unique).
- $T$ sürekli ve kompakt olsun. $0 \le t \le 1$ ile $x = t \, T(x)$'in bütün çözümleri aynı yuvarın içindeyse $T$'nin bir sabit noktası vardır (@thm:eql-leray-schauder). Dirichlet problemi için bütün $tg$'ler için $C^{1,\gamma}(\bar U)$'da bir sınır yeterlidir (@thm:eql-reduction).
- Afin fonksiyonlar her $Qu = 0$ denklemini çözer. Her sınır noktasında telin iki yanında eğimi en çok $K$ olan iki düzlem varsa $|u(x) - u(x_0)| \le K |x - x_0|$'dır (@prop:eql-boundary-gradient). $R$ yarıçapıyla düzgün dışbükey bir bölge üzerinde bu, $K = \sup |\nabla g| + R \sup |D^2 g|$ ile geçerlidir (@lem:eql-bounded-slope).
- Bir çözüm ve ötelemesi de karşılaştırılabilir. Demek ki eğim için sınırdaki sınır içeride de geçerlidir (@prop:eql-gradient-maximum).
- $\operatorname{div} \nabla G(\nabla u) = 0$ ve $|\nabla u| \le K$ ise $u$'nun türevleri sınırlı ölçülebilir katsayılı doğrusal denklemleri çözer. De Giorgi-Nash-Moser teoremi $[\nabla u]_\gamma$'yı sınıra kadar sınırlar (@thm:eql-gradient-holder).
- Pürüzsüz ve düzgün dışbükey bir bölge üzerinde her pürüzsüz tel yalnız bir zar taşır. Bu zar pürüzsüzdür ve bütün grafikler arasında alanı en küçük olandır (@thm:eql-minimal-surface). Aynısı, $D^2 G$ matrisi pozitif tanımlı olan her $G$ yoğunluğu için geçerlidir (@cor:eql-divergence-type).
- $1 < |x| < R$ halkası üzerinde, dış yüksekliği $0$ olan hiçbir zar $\operatorname{arcosh} R$'nin üstüne çıkmaz (@prop:eql-annulus). Bir zar bir tek noktaya tutunamaz (@cor:eql-puncture). Güçlü bir sağ taraf da bir çözümü engelleyebilir (@ex:eql-one-dimension).
- Dondurulmuş katsayılar her adımda alanı düşürür ve hata, sona doğru en çok $\frac{M^2}{1 + M^2}$ olan bir çarpanla azalır (@prop:eql-frozen, @eq:eql-frozen-rate). Newton yöntemi hatanın karesini alır. Denklemin çözümü olmadığında da ikisi ağ üzerinde bir minimum bulur (@ex:eql-no-film).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $W$ | eğimi $s$ olan bir grafik için $\sqrt{1 + s^2}$ sayısı, birim alan başına alanı | @sec:eql-opening |
| $\mathcal{A}(u)$ | bir $u$ fonksiyonunun grafiğinin alanı | @eq:eql-area |
| $c$ | iki halka arasındaki bir zarın sayısı, düşey çekmesinin $2 \pi$'ye bölünmüşü | @eq:eql-first-integral |
| $\operatorname{arcosh} x$ | $\cosh$'un, değerleri en az 0 olan tersi; $x \ge 1$ için $\log\bigl(x + \sqrt{x^2 - 1}\bigr)$'e eşittir | @eq:eql-catenoid |
| $Q$ | katsayıları gradyana bağlı olan kuazi doğrusal bir eliptik operatör, Qu olarak | @def:eql-quasilinear |
| $T$ | Leray-Schauder teoreminin dönüşümü; Dirichlet problemi için $a_{ij}(\nabla v)$ katsayılarıyla çözüm, $Tv$ olarak | @eq:eql-frozen-problem |
| $l^\pm$ | bir sınır noktasında sınır değerlerini arasına alan iki afin fonksiyon | @eq:eql-bounded-slope |
| $K$ | sınır düzlemlerinin eğimi, dolayısıyla bir çözümün gradyanı için bir sınır | @eq:eql-bounded-slope |
| $V_g$ | bir ağın her üçgeni üzerinde doğrusal olan ve verilen sınır değerlerini alan sürekli fonksiyonlar | @sec:eql-computing |
