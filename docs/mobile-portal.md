# LarpGrep no navegador do celular

O portal fica desligado até alguém escolher **Abrir biblioteca no celular** e **Gerar QR** no PC. Os dois aparelhos devem estar na mesma rede local. O QR pode ser usado uma vez e vence em três minutos. A sessão dura até oito horas. **Encerrar acesso**, gerar outro QR ou fechar o processo do LarpGrep encerra a sessão anterior.

No celular, é possível navegar pela biblioteca ou por coleção, abrir e baixar a imagem, criar e renomear coleções e adicionar ou remover imagens de uma coleção. Selecione várias imagens para enviar. O navegador envia uma de cada vez, com limite de 100 MB por imagem, e informa erros individuais.

## Configuração HTTPS

O navegador do celular precisa confiar, sem avisos, no certificado de um destes endereços:

- Um IPv4 privado do PC, presente como endereço IP no campo SAN do certificado.
- Um nome DNS presente no SAN do certificado que resolva para o IPv4 privado do PC dentro da rede.

É possível usar uma autoridade certificadora local, desde que seu certificado público já seja confiável no celular. Guarde a chave privada da autoridade no PC e distribua apenas seu certificado público aos aparelhos autorizados. Outra opção é usar um certificado de uma autoridade pública para um nome que você controla e resolver esse nome para o IP privado na rede local. O LarpGrep não emite certificados nem instala confiança nos aparelhos.

Defina as variáveis no ambiente que inicia o LarpGrep. Exemplo com um certificado emitido para o IP:

```sh
export LARPGREP_MOBILE_BIND=192.168.1.10:8443
export LARPGREP_MOBILE_ORIGIN=https://192.168.1.10:8443
export LARPGREP_MOBILE_CERT=/caminho/para/certificado-e-intermediarios.pem
export LARPGREP_MOBILE_KEY=/caminho/para/chave-privada-do-servidor.pem
```

Mantenha a chave do servidor protegida por permissões locais. Se o firewall exigir uma regra, limite TCP 8443 à sub-rede local. Mantenha a porta sem encaminhamento no roteador. O portal escuta somente no IPv4 privado configurado, restringe os clientes à sub-rede dessa interface e usa HTTPS. O servidor principal do PC e seus controles continuam acessíveis pelo endereço de loopback.
