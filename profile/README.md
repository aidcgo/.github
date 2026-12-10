# AIDC GO Engineering — Public Acceptance Checklists & Reference Diagrams

Use these checklists when preparing a sample, recording its exact configuration and deciding whether a result can be repeated on the next unit.

## Public engineering repositories

- [PX-388 label printing and EPC encoding](https://github.com/aidcgo/px388-handheld-zpl-uhf-rfid-printer-checklist) — Choose media, migrate printer templates and reconcile optional EPC writes against independent readback.
- [PX-60 scan and print](https://github.com/aidcgo/px60-thermal-printer-scan-guide) — Check scan input, print output and job handling on a handheld thermal printer.
- [Vehicle power and recorder wiring](https://github.com/aidcgo/vehicle-tablet-acc-mdvr-wiring-checklist) — Record the harness, ignition state and recorder configuration used in a vehicle bench test.
- [Android HMI peripheral integration](https://github.com/aidcgo/android-hmi-kiosk-ble-serial-checklist) — Test reader, peripheral and controller handoffs on an Android panel PC.
- [Handheld RFID reader and sled integration](https://github.com/aidcgo/rfid-handheld-sled-integration-index) — Check reader-to-host compatibility, regional configuration and repeated inventory reads.

## Field acceptance by workflow

### PX-388 scan and print

Start with the label that must pass inspection at the end of the job.

| Sample task | What to verify |
| --- | --- |
| [Retail shelf and near-expiry labels](https://www.aidcgo.com/solutions/retail-price-markdown-handheld-label-printer/) | Check whether a markdown applies to a whole shelf or one dated pack, then scan the applied label at a test checkout. |
| [Replacement apparel hangtags](https://www.aidcgo.com/solutions/apparel-uhf-rfid-hangtag-handheld-encoding/) | On the optional regional UHF build, compare the EPC on the attached tag with the expected item record using a separate reader. |
| [Carton relabeling at 3PL receiving](https://www.aidcgo.com/solutions/3pl-warehouse-carton-relabeling-handheld-printer/) | Rescan the label after applying it to the target carton. On a peeler build, record the label-removal signal separately. |

For a fleet decision, the [integrated handheld and Bluetooth belt printer comparison](https://www.aidcgo.com/resources/all-in-one-handheld-printer-vs-pda-plus-bluetooth-printer-tco/) uses the same workload to compare handover time, recovery and spare equipment.

### Handover and record integrity

| Setting | Workflow guides |
| --- | --- |
| Assembly and maintenance | [Release the current work instruction at an assembly station](https://www.aidcgo.com/solutions/electronic-work-instructions-esop-station-panel-pc/) · [Carry an aircraft maintenance task card across shifts](https://www.aidcgo.com/solutions/aircraft-maintenance-task-card-rugged-tablet/) |
| Healthcare and life sciences | [Reconcile hospital supply issues and returns](https://www.aidcgo.com/solutions/hospital-supply-room-issue-return-terminal/) · [Match received lots to cold-chain logger records](https://www.aidcgo.com/solutions/pharma-cold-chain-receiving-logger-tablet/) · [Acknowledge a lot at a cleanroom transfer window](https://www.aidcgo.com/solutions/biopharma-cleanroom-material-transfer-terminal/) |
| Transport and inspection | [Hand voyage files and open notes to the next watch](https://www.aidcgo.com/solutions/vessel-bridge-voyage-handover-tablet/) · [Check location and device eligibility for a dangerous-goods handover](https://www.aidcgo.com/solutions/dangerous-goods-transport-zone-2-terminal/) · [Trace a cargo discrepancy to its manifest](https://www.aidcgo.com/solutions/border-cargo-inspection-manifest-tablet/) |
| Emergency response | [Reconcile an offline incident timeline at shift change](https://www.aidcgo.com/solutions/emergency-response-offline-incident-handover-terminal/) |

## Hardware selection centers and English PDFs

| Hardware family | Selection reference |
| --- | --- |
| [Vehicle-mounted tablets](https://www.aidcgo.com/products/vehicle-mounted-tablets/) | [English selection guide (PDF)](https://www.aidcgo.com/wp-content/themes/aidcgo-blocks/assets/AIDC-GO-Vehicle-Mounted-Terminal-Selection-Guide-2026.pdf) |
| [Industrial panel PCs](https://www.aidcgo.com/products/industrial-panel-pcs/) | [English selection guide (PDF)](https://www.aidcgo.com/wp-content/themes/aidcgo-blocks/assets/AIDC-GO-Industrial-Panel-PC-Selection-Guide-2026.pdf) |
| [Industrial rugged tablets](https://www.aidcgo.com/products/rugged-tablets/) | [English selection guide (PDF)](https://www.aidcgo.com/wp-content/themes/aidcgo-blocks/assets/AIDC-GO-Rugged-Tablet-Selection-Guide-2026.pdf) |
| [Rugged notebooks and detachable computers](https://www.aidcgo.com/products/rugged-notebooks/) | [English selection guide (PDF)](https://www.aidcgo.com/wp-content/themes/aidcgo-blocks/assets/AIDC-GO-Rugged-Notebook-Selection-Guide-2026.pdf) |
| [Outdoor rugged tablets](https://www.aidcgo.com/products/outdoor-rugged-tablets/) | Compare the outdoor models in the selection center. |

For printer media, power and interface specifications, use the [PX-388 detailed technical reference (PDF)](https://www.aidcgo.com/wp-content/themes/aidcgo-blocks/assets/datasheets/aidcgo-px-388-detailed-technical-reference-en.pdf).

## Bench videos

- [PX-60 scan-to-print bench test](https://www.aidcgo.com/product/aidcgo-px-60/#scan-print-bench-test) follows a scan through to the printed output.
- [PX-388 setup and label detection](https://www.aidcgo.com/product/aidcgo-px-388/#px388-setup-video) shows battery installation, roll loading and one-at-a-time dispensing on the peeler build.

## Engineering reference drawings

Use the model-specific views to locate visible housings and check nominal enclosure dimensions. Confirm mounting details against the project drawing before fabrication.

- [RT-D10R enclosure and bottom-edge interfaces](https://www.aidcgo.com/products/rt-d10r-10-1-inch-android-industrial-panel-pc/#engineering-drawings-title)
- [RT-V82T tablet body and VH82 dock power and interfaces](https://www.aidcgo.com/products/rt-v82t-8-inch-android-vehicle-mounted-tablet/#engineering-drawings-title)
- [RT-V10T rear enclosure and connector housings](https://www.aidcgo.com/products/rt-v10t-10-1-inch-android-vehicle-mounted-tablet/#engineering-drawings-title)
- [RT-V80T rear enclosure and connector housings](https://www.aidcgo.com/products/rt-v80t-8-inch-android-vehicle-mounted-tablet/#engineering-drawings-title)
- [RT-V10J rear enclosure and connector housings](https://www.aidcgo.com/products/rt-v10j-10-1-inch-windows-vehicle-mounted-tablet/#engineering-drawings-title)
- [RT-V80J rear enclosure and connector housings](https://www.aidcgo.com/products/rt-v80j-8-inch-windows-vehicle-mounted-tablet/#engineering-drawings-title)
- [PX-388 components and nominal enclosure dimensions](https://www.aidcgo.com/product/aidcgo-px-388/#engineering-drawings-title)

## Official channels

[AIDC GO](https://www.aidcgo.com/) · [DEV Community](https://dev.to/aidcgo) · [Hashnode](https://aidcgo.hashnode.dev/)

## Español (Latinoamérica)

- [Cambio de cliente en el andén: conciliar la caja con la etiqueta nueva](https://www.aidcgo.com/es/resources/reetiquetado-cajas-3pl-cambio-cliente-anden/)
- [Faena minera: entregar fotos y hallazgos tras una ronda sin red](https://www.aidcgo.com/es/resources/tablet-mineria-inspeccion-faena-sin-conexion/)
- [Parcelas agrícolas: revisar el sistema de coordenadas al exportar puntos RTK](https://www.aidcgo.com/es/resources/tablet-rtk-linderos-parcelas-exportacion-coordenadas/)
- [Estación MES: asignar la primera pieza tras el cambio de orden](https://www.aidcgo.com/es/resources/panel-pc-industrial-mes-cambio-orden-estacion/)
- [Cámara fría: recuperar la tarea del montacargas después de reconectar](https://www.aidcgo.com/es/resources/terminal-montacargas-camara-fria-reconexion-escaneo/)
- [Mantenimiento: entregar el informe sin conexión por una base con red](https://www.aidcgo.com/es/resources/tablet-uso-rudo-mantenimiento-base-informe-sin-red/)

## Português (Brasil)

- [Impressão no coletor ou na cintura: conferir o destino após a troca de turno](https://www.aidcgo.com/pt-br/resources/coletor-com-impressora-etiqueta-ou-impressora-de-cintura/)
- [Protheus: conferir o recibo da tarefa após a queda da sessão](https://www.aidcgo.com/pt-br/resources/coletor-protheus-troca-turno-sessao-e-confirmacao/)
- [Câmara fria: testar leitura, condensação e retorno à doca](https://www.aidcgo.com/pt-br/resources/coletor-camara-fria-transicao-condensacao-recarga/)
- [Hidrômetros: separar segunda via e lançamento da leitura](https://www.aidcgo.com/pt-br/resources/coletor-hidrometros-leitura-emissao-conta-campo/)
- [SAP EWM: retomar a tela RF sem duplicar a confirmação](https://www.aidcgo.com/pt-br/resources/coletor-sap-ewm-tela-rf-retomada-confirmacao/)
- [Mapas de talhão: conciliar duas versões coletadas sem rede](https://www.aidcgo.com/pt-br/resources/tablet-robusto-agricultura-mapas-talhao-sem-rede/)
- [Troca de IHM: conferir recorte e vedação frontal do painel](https://www.aidcgo.com/pt-br/resources/panel-pc-industrial-ihm-troca-painel-recorte-vedacao/)
- [Celular compartilhado: retomar o inventário após restaurar a permissão Bluetooth](https://www.aidcgo.com/pt-br/resources/sled-rfid-celular-compartilhado-troca-turno-inventario/)
