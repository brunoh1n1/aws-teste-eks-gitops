# Repositório GitOps

O que está na branch `main` é o que roda no cluster. Para mudar algo, abra um pull request.

| Pasta | O que tem |
|---|---|
| `clusters/<cluster>` | O que o Argo CD acompanha em cada cluster |
| `infraestrutura/<cluster>` | Addons: monitoramento, ingress, certificados |
| `aplicacoes/<cluster>` | As suas aplicações |

Para publicar uma aplicação, crie uma pasta em `aplicacoes/<cluster>` com os manifestos e acrescente o
nome dela em `resources`, no `kustomization.yaml` de lá.

Nunca guarde senhas aqui em texto. Use External Secrets, Sealed Secrets ou SOPS.
