# Baixar o BIPX para Windows

**Piloto 1.5.0** · Caixa e pedidos com as mesmas telas do portal. Esta versão inclui o caixa offline para vendas em dinheiro, a integração com equipamentos da estação e o botão **Enviar sugestão**.

| Windows da estação | 64 bits (Intel ou AMD) | 32 bits |
| --- | --- | --- |
| Windows 11 | [Baixar instalador x64 (.exe)](https://github.com/mardesonmax/bipx-downloads/releases/download/v1.5.0/BIPX-1.5.0-Windows-x64.exe) | — |
| Windows 10 22H2 | [Baixar instalador x64 (.exe)](https://github.com/mardesonmax/bipx-downloads/releases/download/v1.5.0/BIPX-1.5.0-Windows-x64.exe) | [Baixar instalador x86 (.exe)](https://github.com/mardesonmax/bipx-downloads/releases/download/v1.5.0/BIPX-1.5.0-Windows-x86.exe) |
| Windows 7 SP1 · edição em teste | [Baixar instalador x64 (.exe)](https://github.com/mardesonmax/bipx-downloads/releases/download/v1.5.0-win7/BIPX-1.5.0-Windows7-SP1-x64.exe) | [Baixar instalador x86 (.exe)](https://github.com/mardesonmax/bipx-downloads/releases/download/v1.5.0-win7/BIPX-1.5.0-Windows7-SP1-x86.exe) |

Confira o **Tipo de sistema** em **Configurações → Sistema → Sobre** ou, no Windows 7, em **Painel de Controle → Sistema**. A edição para Windows 7 exige o **.NET Framework 4.8**. O teste em um computador com Windows 7 SP1 permanece pendente.

## Instalar e atualizar

Feche o BIPX e execute o instalador com o mesmo usuário do Windows que usa o caixa. Abra **BIPX** pelo menu Iniciar.

Para receber futuras versões **piloto**, execute o instalador com a opção `/PILOTO`. Por exemplo, no PowerShell aberto na pasta de download do pacote de 64 bits para Windows 10 ou 11:

```powershell
.\BIPX-1.5.0-Windows-x64.exe /PILOTO
```

Depois, use **Estação → Verificar atualização**. Conclua as vendas em andamento antes de aplicar uma atualização.

[Notas do piloto 1.5.0](https://github.com/mardesonmax/bipx-downloads/releases/tag/v1.5.0) · [Edição Windows 7 SP1](https://github.com/mardesonmax/bipx-downloads/releases/tag/v1.5.0-win7) · [Todas as versões](https://github.com/mardesonmax/bipx-downloads/releases)
