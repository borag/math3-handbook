---
title: Özet
source: content/F2-logic/04-propositional-completeness/summary.md
source_hash: "790f43e7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Sağlamlık: $\Gamma \vdash \varphi$ ise $\Gamma \models \varphi$ olur (@thm:psc-soundness). İspat, türetimler üzerinde bir tümevarımdır ve açık varsayımlar hakkında bir iddia içerir. $\Gamma$'yı sağlayan ama $\varphi$'yi sağlamayan bir atama, yani bir karşı model, $\Gamma \nvdash \varphi$ olduğunu ispatlar. @alg:psc-countermodel ise DPLL ile bir karşı model arar.
- $a \leq b$ için $a \to b = 1$ olan üç değerli bir tablo, RAA dışındaki her kuralda $1$ değerini korur. Bu yüzden $p \vee \neg p$, $\neg \neg p \to p$ ve Peirce yasası sezgici mantıkta türetilemez (@prop:psc-peirce-not-intuitionistic).
- $\Gamma \nvdash \bot$ olduğunda $\Gamma$ tutarlıdır (@def:psc-consistent). Ancak ve ancak $\Gamma \cup \{\neg \varphi\}$ tutarlıysa $\Gamma \nvdash \varphi$ olur. Ayrıca her sonlu alt kümesi tutarlı olan bir küme tutarlıdır (@prop:psc-consistent-iff). Tamlık, şu ifadeye denktir: her tutarlı küme sağlanabilirdir (@prop:psc-completeness-form).
- Maksimal tutarlı bir küme, her $\varphi$ için $\varphi$ ya da $\neg \varphi$ formülünü içerir ve $\neg$, $\wedge$, $\vee$ ile $\to$ bağlaçlarının doğruluk tablolarına uyar (@prop:psc-maximal-properties). Lindenbaum lemması, bütün formüllerin bir listesi yardımıyla her tutarlı kümeyi maksimal tutarlı bir kümeye genişletir (@thm:psc-lindenbaum).
- $p \in \Gamma^*$ için $v(p) = 1$ olan atamanın doğru yaptığı formüller, tam da $\Gamma^*$ kümesinin formülleridir (@lem:psc-truth-lemma). Böylece her tutarlı küme sağlanabilirdir ve $\Gamma \models \varphi$ ise $\Gamma \vdash \varphi$ olur (@thm:psc-completeness, @cor:psc-strong-completeness).
- Sonlu bir $\Gamma$ için bir doğruluk tablosu, $\Gamma \vdash \varphi$ olup olmadığına karar verir (@cor:psc-decidable).
- Kompaktlık teoremi: her sonlu alt kümesi sağlanabilir olan bir formül kümesi sağlanabilirdir (@thm:psc-compactness). Bu teorem, tamlıktan ve türetimlerin sonlu olmasından çıkar. Bir sıralamanın genişletilmesi gibi sonsuz sayıda koşul içeren bir problem, sonlu parçaları çözülebilen bir formül kümesine dönüşür.
- König lemması: ikili dizgilerden oluşan sonsuz bir ağacın sonsuz bir yolu vardır (@thm:psc-konig). Kısmi atamaların ağacı, kompaktlığın ikinci bir ispatını verir (@thm:psc-compactness-konig). Bununla, sonsuz bir haritanın dört renkle bir boyaması vardır ve bir karo kümesi, her sonlu kareyi döşüyorsa düzlemi döşer (@prop:psc-tiling).
- Zorn lemması ile Lindenbaum lemması ve tamlık, herhangi bir değişken kümesi için geçerlidir (@sec:psc-zorn).
