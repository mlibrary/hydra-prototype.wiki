item_jose = Rackham.new(id: 'josepm123123')

item_jose.title = ["josepm123123."]
item_jose.creator = ["Hsiao, Amy Yu-Ching"]
item_jose.abstract = "this is the abstract"
item_jose.subject = ["High-throughput","Drug Screening","3D Co-culture","Microfluid
ics","Spheroid","Prostate Cancer"]
item_jose.discipline = ["Biomedical Engineering"]
item_jose.degreeGrantor = ["University of Michigan, Horace H. Rackham School of Gra
duate Studies"]
item_jose.committeeMember = ["Takayama, Shuichi","Bull, Joseph L.","El-Sayed, Moham
ed","Pienta, Kenneth J.","Taichman, Russell S."]
item_jose.hlbTopLevel = ["Engineering"]
item_jose.hlbSecondLevel = ["Biomedical Engineering"]
item_jose.dateIssued = "2011"
item_jose.dateAvailable = "NO_RESTRICTION"
item_jose.dateAvailable = "2011-09-15T17:11:48Z"
item_jose.dateAccessioned = "2011-09-15T17:11:48Z"

item_jose.apply_depositor_metadata('blancoj@umich.edu')

item_jose.save(:validate=>false)

=======

bf = GenericFile.new(id: 'generi-file123123')

file = open("/l1/dev/blancoj/hydra_test/jose/tjp6781.pdf")

Hydra::Works::UploadFileToGenericFile.call(bf, file)

bf.apply_depositor_metadata('blancoj@umich.edu')

bf.save(:validate=>false)

======

Hydra::Works::GenerateThumbnail.call(bf)

#To examine
pf1.files

#To examine
pf1.thumbnail


=========

extracted_text = Hydra::Works::FullTextExtractionService.run(bf)

bf.build_extracted_text

bf.extracted_text.content = extracted_text

bf.save(:validate=>false)

#To examine it
pf1.extracted_text


=====

item_jose.members << bf

item_jose.save(:validate=>false)


======