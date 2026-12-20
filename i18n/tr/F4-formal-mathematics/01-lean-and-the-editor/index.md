---
title: Lean 4, editör ve infoview
source: content/F4-formal-mathematics/01-lean-and-the-editor/index.md
source_hash: "285dc3b6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1'de Lean ile kısa ispatlar yazdınız ve bunların çoğunu bir web sayfasında yazdınız. Bu kitap daha fazlasını ister: yüz satırlık ispatlar, birbirini içe aktaran dosyalar ve çeyrek milyon teoremlik bir kütüphane. Bu iş için kendi bilgisayarınızda Lean'e, onunla konuşan bir editöre ve Lean'in geri söylediklerini okuma becerisine ihtiyacınız var. @fig:ide-opening bu kitapta olan her şeyin geçtiği yeri gösteriyor: solda bir ispatın kaynağı, sağda imlecin bulunduğu noktadaki ispat durumu.

::: figure fig:ide-opening {fig=f4-ide-opening width=1.0}
Editör ve infoview. Sol bölmede, iki çift sayının toplamının çift olduğunu ispatlayan bir Lean dosyası var. İmleç 7. satırın sonunda. Sağ bölme olan infoview, o noktada ispatlanması gerekenleri gösteriyor: değişkenleri, iki hipotezi ve turnike işaretinden sonra gelen hedefi.
:::

Bu bölüm araçlarla ilgilidir, yeni matematikle değil. Lean 4'ü ve Mathlib'i kurar ve ilk dosyayı açar. Sonra infoview'u satır satır okur ve en sık göreceğiniz dört hata iletisini okur. Son olarak kendi projenizi oluşturur ve takıldığınızda nereye bakacağınızı gösterir. Bölümdeki ispatlar bilerek kolay seçildi, böylece tüm dikkatinizi araçların gösterdiklerine verebilirsiniz.

Bölümü, yanında Lean açıkken okuyun. Her listeyi yazın, imleci liste boyunca gezdirin ve infoview'u metinle karşılaştırın. Kitaptaki her liste, Lean ve Mathlib'in sabit tek bir sürümünde kontrol edildi. @sec:ide-project hangi sürüm olduğunu ve sürümün neden önemli olduğunu söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ispat asistanının ne olduğunu ve Lean, Lake, elan ve Mathlib'in her birinin ne yaptığını söylemek;
- Lean 4'ü ve Mathlib'i kurmak, VS Code'da ya da web editöründe bir dosya açmak;
- `import`, `#check`, `#eval`, `#print`, `example`, `theorem`, yorumlar ve docstring'lerle bir Lean dosyası yazmak ve sembollerini kısaltmalarla yazmak;
- infoview'daki bir hedefi okumak: her taktikten önce ve sonra değişkenleri, hipotezleri, turnike işaretini ve hedefi;
- bir tip uyuşmazlığını, bilinmeyen bir tanımlayıcıyı, başarısız bir taktiği ve çözülmemiş bir hedefi okumak ve her birini düzeltmek;
- bir ispatın bir kısmını sonraya bırakmak için `sorry` kullanmak ve her `sorry`'yi `#print axioms` ile bulmak;
- Mathlib'in sabit bir sürümüne bağlı bir Lake projesi oluşturmak;
- dokümantasyonda bir lemma bulmak, kaynağını okumak ve en küçük çalışan örnekle bir soru sormak.

## Ön koşullar

F1, Bölüm 12'ye ve en çok da @sec:paper-to-lean kısmına ihtiyacınız var: `intro`, `exact`, `rw`, `rcases`, `use`, `constructor` ve `ring` taktiklerine ve bir [[tactic|taktiğin]] anlamına (@def:tactic). Örneklerde F1, Bölüm 3 ve 7'deki çift sayılar, toplamlar ve tümevarım kullanılıyor. Bu bölümde A1 kullanılmıyor.

Program kurabileceğiniz bir bilgisayara ve Mathlib için yaklaşık 7 GB boş disk alanına ihtiyacınız var. Program kuramıyorsanız, @sec:ide-install kısmındaki web editörü, @sec:ide-project kısmındakiler dışında bu bölümün tüm listelerini çalıştırır.
