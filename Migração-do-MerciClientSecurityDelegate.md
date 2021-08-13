# Migração do SecurityDelegate

O protocolo `MerciClientSecurityDelegate` foi atualizado e agora ele conta com duas funções
- `externalToken`
- `retryToken`

## Exemplo

```swift
import MerciKit

class SampleSecurityDelegate: MerciClientSecurityDelegate {

    public func externalToken(completion: @escaping (Result<String, Error>) -> Void) {
        completion(.success("0123456789"))
    }
    
    public func retryToken(status: String, completion: @escaping (Result<String, Error>) -> Void) {
        completion(.success("0123456789"))
    }

}
```

### Tabela de status

| Status | Descrição |
| ------ | --------- |
| `412`  | Token inválido na API de validação |


