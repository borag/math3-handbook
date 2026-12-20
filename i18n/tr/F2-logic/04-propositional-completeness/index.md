---
title: Önerme mantığı için sağlamlık ve tamlık
source: content/F2-logic/04-propositional-completeness/index.md
source_hash: "9829f9ee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, $\Gamma \models \varphi$ ilişkisini doğruluk üzerinden tanımladı: $\Gamma$ kümesinin bütün formüllerini doğru yapan her doğruluk ataması $\varphi$'yi de doğru yapar. Bölüm 3, $\Gamma \vdash \varphi$ ilişkisini ispat üzerinden tanımladı: doğal çıkarımın bir türetimi $\varphi$ ile biter ve açık varsayımları $\Gamma$ içindedir. Bu iki tanımın ilk bakışta ortak bir yanı yoktur. Biri değişkenlerden $\{0, 1\}$ kümesine giden fonksiyonlarla ilgilidir, öbürü formüllerin sonlu ağaçlarıyla. Bu bölüm ikisinin örtüştüğünü ispatlar. Bölüm 3'teki @fig:pnd-opening bir türetimi gösterir, @fig:psc-opening ise örtüşmenin iki yönünü gösterir.

::: figure fig:psc-opening {fig=f2-psc-opening width=0.95}
Bölümün iki ilişkisi. Solda $\Gamma \vdash \varphi$: Bölüm 3'ün kurallarıyla kurulmuş, formüllerden oluşan sonlu bir ağaç. Sağda $\Gamma \models \varphi$: bütün doğruluk atamaları üzerine bir koşul. Sağlamlık soldan sağa (@sec:psc-soundness), tamlık sağdan sola (@sec:psc-completeness) gider. Kompaktlık (@sec:psc-compactness) bu ikisinden çıkar, çünkü bir türetim sonlu sayıda varsayım kullanır.
:::

$\vdash$ ilişkisinden $\models$ ilişkisine giden yön sağlamlıktır: her kural doğruluğu korur, bu yüzden türetilebilen her formül varsayımların doğru olduğu yerde doğrudur. İspat, türetimler üzerinde tek bir tümevarımdır. $\models$ ilişkisinden $\vdash$ ilişkisine giden yön tamlıktır ve daha zordur. $\varphi$'nin türetilemediği bir $\Gamma$ kümesi için, $\Gamma$'yı doğru, $\varphi$'yi yanlış yapan bir doğruluk ataması kurmalıyız. Bu atamayı formüllerin kendisinden kurarız. $\Gamma \cup \{\neg \varphi\}$ kümesini her formüle karar veren bir kümeye genişletir ve atamayı bu kümeden okuruz.

İki sonuç çıkar. Sonlu bir kümeden türetilebilirlik, bir doğruluk tablosuyla karara bağlanabilir. Ayrıca bir formül kümesinin her sonlu alt kümesi sağlanabilirse küme de sağlanabilirdir: bu, kompaktlık teoremidir. Kompaktlığı ikinci kez, sonsuz ağaçlar üzerine bir lemma olan König lemması ile ispatlarız ve onu sonsuz haritaları boyamak ve düzlemi döşemek için kullanırız. Bölüm 7 aynı teoremleri birinci mertebeden mantık için ispatlar ve ispatı bu bölümün planını adım adım izler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sağlamlık teoremini türetimler üzerinde tümevarımla ispatlamak ve bir formülün türetilemediğini göstermek için bir doğruluk ataması kullanmak;
- üç değerli bir tabloyla bir formülün sezgici mantıkta türetilemediğini göstermek;
- tutarlı kümelerle ve maksimal tutarlı kümelerle çalışmak ve Lindenbaum lemmasını ispatlamak;
- tamlık teoremini doğruluk lemması üzerinden ispatlamak ve türetilebilirliğe bir doğruluk tablosuyla karar vermek;
- kompaktlık teoremini iki yolla, tamlıkla ve König lemmasıyla ispatlamak;
- kompaktlığı sonsuz koşul kümelerine, örneğin sonsuz haritaların boyanmasına ve düzlemin döşenmesine uygulamak.

## Ön koşullar

Bu kitabın Bölüm 1 ve 3'üne ihtiyacınız var. Bölüm 1'den: doğruluk atamaları ve onların formüllere genişletilmesi (@def:plf-truth-assignment, @thm:plf-valuation-extension), sağlanabilir kümeler (@def:plf-satisfiable), anlamsal sonuç (@def:plf-consequence, @prop:plf-consequence-unsat) ve formüller üzerinde tümevarım (@thm:plf-induction-formulas). Bölüm 3'ten: türetimler (@def:pnd-derivation, @def:pnd-derivable), RAA kuralı, türetimler üzerinde tümevarım (@lem:pnd-induction-derivations) ve @sec:pnd-derived-rules kısmındaki türetimlere ilişkin olgular. F1'den [[countable-set|sayılabilir kümelere]] (@def:countable) ve F1, Bölüm 10'daki sonlu listelerin sayılabilir kümesine (@prop:card-finite-sequences) ihtiyacınız var. Bölüm 2 yalnızca @sec:psc-soundness kısmındaki program için kullanılır.
