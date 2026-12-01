<p align="center">
  <img src="one-ui-2.5-banner.jpg" alt="One UI 2.5 GSI Banner" width="100%">
</p>

# WORK IN PROGRESS

*******************************************
# OneUi-2.5-GSI
GSI da OneUI 2.5 para vários celulares com partição dinâmica (AB), arm64 (64bits) e snapdragon 4xx/6xx/7xx que esteve no Android 10
*******************************************
# AVISO
Não me responsabilizo por quaisquer danos, bricks ou uso indevido da GSI, apenas disponibilizei pois não achei uma GSI universal essa one ui
********************************************
# OBSERVAÇÃO:
ainda não testada
********************************************
# INFORMAÇÃO
a GSI tá sendo feita em um firmware do SM-A715F com ajuda da ErfanGSI e Xubuntu, não tem nada malicioso na .img
********************************************
# IMPORTANTE
GSIs não foram feitas para ser flasheadas do jeito como um firmware normal
********************************************
# REQUISITOS
- [x] Celular com Snapdragon 4xx/6xx/7xx (ex: Moto E7 Plus)

- [x] Celular em que a stock ROM seja do Android 10 (VNDK v29)

- [x] Celular ter suporte para Project Treble (Android 8.0>> já começou a ter)

- [x] Celular ser AB (ter partições dinâmicas) e arm64 (64 bits)

- [x] O aparelho precisa aceitar GSI/Treble e ter partição compatível com GSI AB
********************************************
# BUGS E FALHAS DA GSI
- [x] brilho
- [ ] câmera
- [ ] áudio
- [ ] bluetooth
- [ ] microfone
********************************************
# ATENÇÃO
Se quando você flasheou a GSI e botou fastboot -w e fastboot reboot no ADB e ele travou na Splash screen, provavelmente é normal, esperar 10 a 15 minutos para aparecer a bootanimation, se mesmo depois de 10 a 15 minutos continuar na Splash screen ou ir pro fastboot, quer dizer que a rom não subiu, não refaça o flash se isso acontecer, porque você já viu que não subiu, é porque o aparelho não é compatível ou tem algum problema que não seja o Project Treble.
********************************************
# ABSURDAMENTE IMPORTANTE
flashear apenas no Fastbootd usando o comando *fastboot reboot fastboot* no terminal do program-tool ou ADB para entrar no modo FASTBOOTD; quando a .img terminar de flashear, antes do fastboot -w e fastboot reboot, desative o vbmeta.img usando o comando *fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img* e a vbmeta não vem com a GSI, precisa da vbmeta da stock rom (extraindo a stock rom e pegando a vbmeta e colocando dentro da pasta program-tool).
e se o comando não funcionar coloque:

• *fastboot --disable-verity --disable-verification flash vbmeta_a vbmeta.img*

• *fastboot --disable-verity --disable-verification flash vbmeta_b vbmeta.img*