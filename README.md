# DCAT-AP.at

Repository für die Entwicklung der österreichischen Variante von DCAT-AP als Metadatenschema für die Bereitstellung von (offenen) Daten bzw. deren Metadaten auf Portalen der öffentlichen Verwaltung und der Zivilgesellschaft.

Work in progress!

Die Dokumentation wird mit Hilfe von [RDForms-specs](https://bitbucket.org/metasolutions/rdforms-specs/) erstellt.

## Vokabulare

SKOS-Vokabulare liegen unter `concept/<name>/`. Die Quelle ist jeweils `<name>.ttl`; JSON-LD, RDF/XML und die HTML-Seiten werden daraus erzeugt:

```
pip install rdflib
python3 tools/build_vocab.py
```

| Vokabular | Konzeptschema | Verwendung |
| --- | --- | --- |
| [Erhebungsform](concept/erhebungsform/index.html) | `http://dcat-ap.at/concept/erhebungsform/` | `dcterms:type` an `prov:Activity` (`prov:wasGeneratedBy`) eines Datenprodukts |
| [Ressourcentyp](concept/resourcetype/index.html) | `http://dcat-ap.at/concept/resourcetype/` | `dcterms:type` an `dcat:Dataset`; `Dataproduct` kennzeichnet ein Datenprodukt |
| [Inhaltlicher Merkmalstyp](concept/merkmalstyp/index.html) | `http://dcat-ap.at/concept/merkmalstyp/` | `dcterms:type` an einem Merkmal (`dcatat:Variable`); bestimmt die StatDCAT-AP-Rolle (dimension, measure, attribute) |
| [Erhebungsart](concept/erhebungsart/index.html) | `http://dcat-ap.at/concept/erhebungsart/` | `dcatat:collectionMode` an einem erhobenen Merkmal |
| [Typ der Flagvariable](concept/flagtyp/index.html) | `http://dcat-ap.at/concept/flagtyp/` | `dcatat:flagType` an einer Flagvariable |
| [Beobachtungseinheit](concept/beobachtungseinheit/index.html) | `http://dcat-ap.at/concept/beobachtungseinheit/` | `stat:statUnit` am Datensatz (Eigenschaft „Einheit“: was wird beobachtet bzw. gezählt); bei „andere“ Freitext in `dcatat:statUnitDescription` |

Die Konzept-URIs lösen erst auf, wenn `dcat-ap.at` auf diese Seiten weiterleitet.