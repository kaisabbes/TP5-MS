# TP5 : Configuration centralisée avec Spring Cloud Config

Matière : Architecture MicroServices, filière MPSRCC1, Faculté des Sciences de Sfax.
Auteur : **Abbes Kais**

## Architecture

| Module | Port | Rôle |
|---|---|---|
| `eureka-service` | 8761 | Annuaire des services |
| `config-service` | 9999 | Serveur de configuration (lit `calculatrice-config-repo`) |
| `calcul-service` | 8081 | Client de config (`@Value`, `@RefreshScope`) |
| `historique-service` | 8082 | Client de config (`@ConfigurationProperties`) |
| `gateway-service` | 8888 | Passerelle |

Ordre de lancement : `eureka-service` → `config-service` → `calcul-service` → `historique-service` → `gateway-service`.

Le dossier `calculatrice-config-repo` doit être un dépôt Git avec au moins un commit
(`git init`, `git add .`, `git commit -m "Configuration initiale de la calculatrice"`).

## Captures

### 1. Serveur de configuration : `GET http://localhost:9999/calcul-service/default`

<img width="1822" height="327" alt="Capture d&#39;écran 2026-12-06 154056" src="https://github.com/user-attachments/assets/4232b27a-4c24-430d-89e5-cd830c5517a6" />


### 2. Swagger UI : endpoints de calcul-service

<img width="1917" height="967" alt="Capture d&#39;écran 2026-11-24 150332" src="https://github.com/user-attachments/assets/9f0fc4b9-2e6e-48b7-831e-abe2d215dc2e" />


### 3. `GET /calcul/config`

<img width="1917" height="977" alt="Capture d&#39;écran 2026-11-24 150247" src="https://github.com/user-attachments/assets/24267825-1c6c-40ff-947d-0ef1371670d3" />

### 4. `GET /actuator/health`

<img width="1917" height="971" alt="Capture d&#39;écran 2026-11-24 150218" src="https://github.com/user-attachments/assets/96805064-a79b-4429-87dd-07c8e91b6852" />


### 5. `GET /calcul/soustraction?a=5&b=6`

<img width="1917" height="985" alt="Capture d&#39;écran 2026-11-24 150145" src="https://github.com/user-attachments/assets/5164616e-243c-4736-8388-0aebb30b5441" />
