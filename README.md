# WorkPulse One Fingerprint Bridge

**The official Windows bridge developed for WorkPulse One and the ZKTeco ZK9500 fingerprint reader.**

WorkPulse One Fingerprint Bridge is a Windows application designed to provide local communication between the WorkPulse One workforce attendance platform and a connected ZKTeco ZK9500 fingerprint reader.

**Platform:** Windows 10 / Windows 11 (64-bit)  
**Device:** ZKTeco ZK9500  
**Local HTTP service:** `http://localhost:5050`  
**Status endpoint:** `http://localhost:5050/api/status`  
**WebSocket endpoint:** `ws://localhost:5050/ws`

> WorkPulse One Fingerprint Bridge is independently developed software. It is not an official ZKTeco product and is not affiliated with, endorsed by, or sponsored by ZKTeco.

---

## 1. Features

- Local communication with the ZKTeco ZK9500 fingerprint reader.
- HTTP status endpoint.
- WebSocket communication.
- Integration with the WorkPulse One platform.
- Windows installation and uninstallation.
- Localhost-based service architecture.

The Bridge is a supporting component of WorkPulse One. Employee management, attendance records, company accounts and related application features are handled by the WorkPulse One platform.

## 2. Download

Download the latest version:

**[Download WorkPulse One Fingerprint Bridge](https://github.com/jospin520/workpulse-one-fingerprint-bridge/releases/latest)**

All available versions and release notes are published on the GitHub Releases page.

## 3. System Requirements

Before installing the Bridge, ensure that you have:

- Windows 10 or Windows 11 (64-bit).
- A ZKTeco ZK9500 fingerprint reader.
- A working USB connection.
- The required ZKTeco drivers and SDK/runtime components installed separately.

**Important:** The WorkPulse One installer does not include ZKTeco drivers or SDK components. These must be obtained separately from an official ZKTeco source or authorized distributor.

Third-party components remain subject to their respective licences and terms of use.

## 4. Installation

1. Install the required ZKTeco drivers and SDK components.
2. Download `WorkPulseOne-Fingerprint-Bridge-Setup.exe`.
3. Run the installer.
4. Follow the Windows installation instructions.
5. Connect the ZKTeco ZK9500 reader.
6. Start the Bridge if it does not start automatically.
7. Verify the local service by opening:

   `http://localhost:5050/api/status`

8. Return to WorkPulse One and follow the biometric instructions in the application.

## 5. Local Communication

The Bridge provides the following local endpoints:

| Service | Address |
|---|---|
| HTTP status | `http://localhost:5050/api/status` |
| WebSocket | `ws://localhost:5050/ws` |

The service is designed for local communication on the same computer.

**Security note:** Do not expose these endpoints directly to the public internet or an untrusted network.

## 6. Uninstallation

To uninstall the Bridge:

1. Open Windows Settings.
2. Go to Installed Apps.
3. Find WorkPulse One Fingerprint Bridge.
4. Select Uninstall.

The uninstaller removes the Bridge application and its shortcuts.

Separately installed ZKTeco drivers and SDK components are not removed by the Bridge uninstaller.

## 7. Troubleshooting

**The status endpoint does not open**

- Check whether the Bridge is installed and running.
- Try opening `http://localhost:5050/api/status` again.

**The fingerprint reader is not detected**

- Check the USB connection.
- Verify that the required ZKTeco drivers and SDK components are installed.

**Missing dependencies**

- Install or repair the required ZKTeco components from an authorized source.
- Restart the Bridge.

**The reader is detected, but biometric operations do not complete**

- Verify the connection between WorkPulse One and the local Bridge.
- Follow the instructions displayed in WorkPulse One.
- Device detection does not guarantee that every enrollment or matching workflow has been validated on every computer.

## 8. Security and Privacy

The Bridge is designed to operate through localhost endpoints.

Users should:

- Keep the Bridge on the intended local computer.
- Avoid exposing its local service to external networks.
- Use authorized WorkPulse One accounts.
- Follow applicable privacy and biometric-data requirements.
- Avoid publishing diagnostic logs containing personal or biometric information.

## 9. Ownership and Licence

WorkPulse One Fingerprint Bridge is proprietary software.

Copyright © 2026 Jospin Cinesha Hamuli.  
Developed for the WorkPulse One project, presented under the JIREH TECHNOLOGIES INNOVATIONS name.

The original Bridge software, source code, installer and documentation are protected by applicable intellectual property laws.

Use of this software is subject to the terms described in the `LICENSE` file.

No permission is granted to copy, modify, redistribute, sublicense, publish or sell the original Bridge software without prior written authorization from the copyright holder, except where expressly permitted by applicable law.

ZKTeco names, trademarks, SDKs, drivers and third-party components remain the property of their respective owners and are governed by their own licences.

---

# VERSION FRANÇAISE

## Présentation

**WorkPulse One Fingerprint Bridge** est un logiciel Windows développé pour assurer la communication locale entre la plateforme de gestion des présences WorkPulse One et le lecteur d'empreintes digitales ZKTeco ZK9500.

Le Bridge fonctionne sur l'ordinateur Windows auquel le lecteur est connecté.

Il constitue un composant complémentaire de WorkPulse One. La gestion des employés, des entreprises et des enregistrements de présence reste assurée par la plateforme WorkPulse One.

## Fonctionnalités

- Communication locale avec le lecteur ZKTeco ZK9500.
- Service HTTP local.
- Communication WebSocket.
- Intégration avec WorkPulse One.
- Installation et désinstallation sous Windows.

## Téléchargement

**[Télécharger WorkPulse One Fingerprint Bridge](https://github.com/jospin520/workpulse-one-fingerprint-bridge/releases/latest)**

Toutes les versions et leurs notes de publication sont disponibles dans la section Releases.

## Configuration requise

- Windows 10 ou Windows 11 en 64 bits.
- Lecteur d'empreintes digitales ZKTeco ZK9500.
- Connexion USB fonctionnelle.
- Pilotes et composants SDK/runtime ZKTeco requis, installés séparément.

**Important :** l'installateur WorkPulse One Fingerprint Bridge ne contient pas les pilotes ni le SDK ZKTeco. Ces composants doivent être obtenus séparément auprès d'une source officielle ZKTeco ou d'un distributeur autorisé.

Ils restent soumis aux licences et conditions de leurs propriétaires respectifs.

## Installation

1. Installez les pilotes et composants SDK ZKTeco nécessaires.
2. Téléchargez `WorkPulseOne-Fingerprint-Bridge-Setup.exe`.
3. Exécutez l'installateur.
4. Suivez les instructions d'installation de Windows.
5. Connectez le lecteur ZKTeco ZK9500.
6. Démarrez le Bridge s'il ne démarre pas automatiquement.
7. Vérifiez le fonctionnement du service à l'adresse :

   `http://localhost:5050/api/status`

8. Retournez dans WorkPulse One et suivez les instructions biométriques de l'application.

## Communication locale

Le Bridge utilise les adresses suivantes :

| Service | Adresse |
|---|---|
| État HTTP | `http://localhost:5050/api/status` |
| WebSocket | `ws://localhost:5050/ws` |

Le service est conçu pour une communication locale sur le même ordinateur.

**Sécurité :** ne rendez pas ces adresses accessibles directement depuis Internet ou un réseau non fiable.

## Désinstallation

Pour désinstaller le Bridge :

1. Ouvrez les paramètres Windows.
2. Accédez aux applications installées.
3. Recherchez WorkPulse One Fingerprint Bridge.
4. Sélectionnez Désinstaller.

La désinstallation supprime le Bridge et ses raccourcis. Les pilotes et composants SDK ZKTeco installés séparément ne sont pas supprimés.

## Dépannage

**Le service local ne répond pas**

- Vérifiez que le Bridge est installé et en cours d'exécution.
- Essayez à nouveau d'ouvrir `http://localhost:5050/api/status`.

**Le lecteur n'est pas détecté**

- Vérifiez la connexion USB.
- Vérifiez l'installation des pilotes et composants SDK ZKTeco requis.

**Dépendances manquantes**

- Installez ou réparez les composants ZKTeco nécessaires depuis une source autorisée.
- Redémarrez le Bridge.

**Le lecteur est détecté, mais les opérations biométriques ne fonctionnent pas**

- Vérifiez la connexion entre WorkPulse One et le Bridge.
- Suivez les instructions affichées dans l'application.
- La détection du lecteur ne garantit pas que toutes les opérations d'enrôlement et de comparaison ont été validées sur tous les ordinateurs.

## Sécurité et confidentialité

Le Bridge est conçu pour fonctionner à travers des adresses locales localhost.

Les utilisateurs doivent :

- Conserver le Bridge sur l'ordinateur prévu.
- Éviter d'exposer le service local à des réseaux externes.
- Utiliser des comptes WorkPulse One autorisés.
- Respecter les règles applicables à la confidentialité et aux données biométriques.
- Éviter de publier des journaux techniques contenant des données personnelles ou biométriques.

## Propriété et licence

WorkPulse One Fingerprint Bridge est un logiciel propriétaire.

Copyright © 2026 Jospin Cinesha Hamuli.  
Développé pour le projet WorkPulse One, présenté sous le nom JIREH TECHNOLOGIES INNOVATIONS.

Le logiciel original, son code source, son installateur et sa documentation sont protégés par les lois applicables en matière de propriété intellectuelle.

Son utilisation est soumise aux conditions décrites dans le fichier `LICENSE`.

Aucune autorisation de copier, modifier, redistribuer, sous-licencier, publier ou vendre le logiciel original n'est accordée sans autorisation écrite préalable du titulaire des droits, sauf disposition contraire prévue par la loi applicable.

Les noms, marques, SDK, pilotes et composants tiers de ZKTeco restent la propriété de leurs détenteurs respectifs et sont soumis à leurs propres licences.
