# Baixar o BIPX para Windows

**Piloto 1.5.0** · Caixa e pedidos com as mesmas telas do portal. Esta versão inclui o caixa offline para vendas em dinheiro, a integração com equipamentos da estação e o botão **Enviar sugestão**.

| Windows da estação | 64 bits (Intel ou AMD) | 32 bits |
| --- | --- | --- |
| Windows 11 | [Baixar instalador x64 (.exe)](https://github.com/mardesonmax/bipx-downloads/releases/download/v1.5.0/BIPX-1.5.0-Windows-x64.exe) | — |
| Windows 10 22H2 | [Baixar instalador x64 (.exe)](https://github.com/mardesonmax/bipx-downloads/releases/download/v1.5.0/BIPX-1.5.0-Windows-x64.exe) | [Baixar instalador x86 (.exe)](https://github.com/mardesonmax/bipx-downloads/releases/download/v1.5.0/BIPX-1.5.0-Windows-x86.exe) |
| Windows 7 SP1 · edição em teste | [Baixar instalador x64 (.exe)](https://github.com/mardesonmax/bipx-downloads/releases/download/v1.5.0-win7/BIPX-1.5.0-Windows7-SP1-x64.exe) | [Baixar instalador x86 (.exe)](https://github.com/mardesonmax/bipx-downloads/releases/download/v1.5.0-win7/BIPX-1.5.0-Windows7-SP1-x86.exe) |

Confira o **Tipo de sistema** em **Configurações → Sistema → Sobre** ou, no Windows 7, em **Painel de Controle → Sistema**. A edição para Windows 7 exige o **.NET Framework 4.8**. O teste em um computador com Windows 7 SP1 permanece pendente.

## Instalar e atualizar

Feche o BIPX, dê dois cliques no instalador e abra **BIPX** pelo menu Iniciar. Use o mesmo usuário do Windows que opera o caixa.

**Atualizações da loja.** Em uma instalação nova, o BIPX já consulta automaticamente o canal das lojas. Quando houver uma versão liberada nesse canal, você poderá instalá-la em **Estação → Verificar atualização**. Conclua as vendas em andamento antes de aplicar a atualização.

Na publicação da 1.5.0, apenas o canal de testes recebeu os arquivos de atualização. O selo **Latest** no GitHub indica qual versão baixar pela página.

**Opcional para quem testa versões antecipadas.** A opção `/PILOTO` inscreve o usuário do Windows no canal de testes. Para participar, execute o instalador uma vez com essa opção. Exemplo no PowerShell para Windows 10 ou 11 de 64 bits:

```powershell
.\BIPX-1.5.0-Windows-x64.exe /PILOTO
```

[Notas do piloto 1.5.0](https://github.com/mardesonmax/bipx-downloads/releases/tag/v1.5.0) · [Edição Windows 7 SP1](https://github.com/mardesonmax/bipx-downloads/releases/tag/v1.5.0-win7) · [Todas as versões](https://github.com/mardesonmax/bipx-downloads/releases)
