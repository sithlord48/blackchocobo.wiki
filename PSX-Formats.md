### Virtual Memory Cards
Virtual memory cards come in several formats but they all are psx card thats consists of 15 save and one headerblock. optionally some formats have additional headers and / or footer data.

 Ext | Format Desc
---- |-----------
*.mcr | Common Emulator format (Virtual Memory Card)
*.mcd | Common Emulator format (Virtual Memory Card)
*.mci | Common Emulator format (Virtual Memory Card)
*.mc | Common Emulator format (Virtual Memory Card)
*.ddf | Common Emulator format (Virtual Memory Card)
*.ps | Common Emulator format (Virtual Memory Card)
*.psm | Common Emulator format (Virtual Memory Card)
*.bin | Common Emulator format (Virtual Memory Card)
*.vgs | Memory Card from Virtual Game Station
*.mem | Memory Card from Virtual Game Station
*.gme | Dex drive format virtual memory card
*.VM1 | Internal PSX Memory Card on PS3 (Virtual Memory Card)
*.VMP | VMC format used by the PSP and PsVita

### Single Slot Exports Types

Ext | Format Description
-----   | --------
*.PSV   | Single save "Exported" by a PS3.
PSX RAW | A Raw PSX memory card "file" extracted from a real or virtual memory card
*.mcs | Psx Game Edit Save
*.ps1 | Memory Juggle Save
*.psx | XP AR GS Caetla Save
*.mcb | Smart Link format
*.mcx | Dantel Format
*.pda | Dantel Format

#### Psx Raw Files
Valid Names: Depends on region, Name matches Id of disc#1 . FF7-S## where ## is 01-15 and changes the slot shown on the load / save screen as well as the icon seen in the built in memory card manager .

Country| PSX FileName Example
---------- | --------------
 US       |  BASCUS-94163FF7-S05
 UK       |  BESCES-00867FF7-S15
 French |  BESCES-00868FF7-S01
 German |  BESCES-00867FF7-S08
 Spanish |  BESCES-00867FF7-S02
 Japan    |  BISLPS-00700FF7-S04
 Japan ("International") |  BISLPS-01057FF7-S06
 
 Other Notes: 
   - A valid name is required when a ff7
   - Raw file stored on a playstation memory card. Real or Virtual. 
   - Named like all psx games  [REGION]-[GAMEID][GameString].
   - FF7-S## is the "name" seen in the Playstation's memory card manager. 

#### PSV Format
Valid File Names: Based on PSX name above. Replaces the "FF7-S##" with shift-js text (in hex)

Country| PSX FileName| PSV FileName
---------- | --------------|-----------|
 US       |  BASCUS-94163FF7-S05| BASCUS-941634646372D533035.psv
 UK       |  BESCES-00867FF7-S15|BESCES-008674646372D533135.psv
 French |  BESCES-00868FF7-S01|  BESCES-008684646372D533031.psv
 German |  BESCES-00867FF7-S08|  BESCES-008674646372D533038.psv
 Spanish |  BESCES-00867FF7-S02|  BESCES-008674646372D533032.psv
 Japan |  BISLPS-00700FF7-S04|  BISLPS-007004646372D533034.psv
 Japan ("International") |  BISLPS-01057FF7-S06|  BISLPS-010574646372D533036.psv

Other Notes:
  - A valid name is required to export this format.
  - PSX Name is stored in the header

