# Para Usuários
### -Criar um Disco:

###  `Disco* disco_cria(char* nome, unsigned long tamanho);`

_____char* nome_____ : O nome que você irá dar ao seu disco (Exemplo: "Disco C", "Disco D", "Disco Zeta")

_____unsigned long tamanho_____ : O tamanho em Bitys do seu Disco

### -Gravar um Arquivo no Disco:

###  `TipoRetorno disco_grava(Disco* d, char* nomeArquivo);`

_____Disco* d_____ : O local aonde o Disco que você criou está

_____char* nomeArquivo_____ : O nome do arquivo que você quer passar para alocar no disco (Exemplo: "a.txt", "praia.jpg", "Another_brick_in_the_wall.mp3")

### -Recuperar um Arquivo em Disco:

###  `TipoRetorno disco_recupera(Disco* d, char* nome, FILE* arquivoFisico);`

_____Disco* d_____ : O local aonde o Disco que você criou está

_____char* nome_____ : O nome do arquivo que está alocado em Disco

_____FILE* arquivoFisico_____ : O local aonde você quer gravar os bits de volta

### -Deletar um Arquivo do Disco:

###  `TipoRetorno disco_remove(Disco* d, char* nome);`

_____Disco* d_____ : O local aonde o Disco que você criou está

_____char* nome_____ : O nome do arquivo que está alocado em Disco que você deseja excluir.

