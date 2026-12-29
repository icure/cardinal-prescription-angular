# Cardinal Prescription Angular

![ui-component](https://img.shields.io/badge/ui--component-1f6feb)
![belgium](https://img.shields.io/badge/belgium-d97706)
![cardinal](https://img.shields.io/badge/cardinal-7c3aed)
![e-prescription](https://img.shields.io/badge/e--prescription-7c3aed)
![sam](https://img.shields.io/badge/sam-7c3aed)
![angular](https://img.shields.io/badge/angular-555555)
![typescript](https://img.shields.io/badge/typescript-555555)
[![npm version](https://img.shields.io/npm/v/@icure/cardinal-prescription-be-angular)](https://www.npmjs.com/package/@icure/cardinal-prescription-be-angular)

Angular components that let healthcare professionals search for medicines, create electronic prescriptions, and send and print them.

> [!NOTE]
> This library works with the Belgian SAM medicines database and Recip-e.

![The window to create a prescription, with dosage, duration and dates](docs/images/create-prescription.png)

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Components](#components)
- [Services](#services)
- [Run the demo](#run-the-demo)
- [Before going to production](#before-going-to-production)
- [Development](#development)
- [Related projects](#related-projects)
- [Help](#help)
- [License](#license)

## Features

- **Certificate management**: save the eHealth certificate in the browser, encrypted with its password.
- **Medication search**: find medicines in SAM v2, with prices, reimbursement, supply problems and safety information.
- **Prescription creation**: write structured or free-text posology, with suggestions, standard dosages and cheaper alternatives.
- **Sending**: send prescriptions to Recip-e through the [Freehealth Connector](https://github.com/icure/freehealth-connector) (FHC).
- **Printing**: show and print the proof of electronic prescription for the patient.
- **Languages**: French, Dutch, German and English.

For healthcare professionals, the [user guide](docs/user-guide.md) explains how to create a prescription step by step.

## Requirements

- An Angular application. The library is built and tested with Angular 19.
- An iCure account for a healthcare professional, to access SAM. In the [Cockpit](https://cockpit.icure.dev), [create the healthcare professional](https://docs.icure.com/cockpit/how-to/how-to-manage-hcp#creating-an-hcp), then [generate an authentication token](https://docs.icure.com/cockpit/how-to/how-to-manage-hcp#generating-an-authentication-token).
- A valid eHealth certificate (acceptance or production), to send prescriptions

## Installation

With npm:

```bash
npm install @icure/cardinal-prescription-be-angular
```

With Yarn, also add the packages that the library needs:

```bash
yarn add @icure/cardinal-prescription-be-angular @icure/be-fhc-lite-api@0.6.6 @icure/cardinal-be-sam-sdk@^0.0.1 @icure/medication-sdk@0.0.22 jsbarcode@^3.11.6 uuid@^11.0.0
```

## Quick start

This component connects to SAM, searches for medicines and creates prescriptions:

```typescript
import { ChangeDetectorRef, Component, inject, OnInit } from '@angular/core';
import { CommonModule } from '@angular/common';
import { CardinalBeSamSdk, Credentials } from '@icure/cardinal-be-sam-sdk';
import {
  MedicationSearchComponent,
  MedicationType,
  PrescribedMedicationType,
  PrescriptionModalComponent,
  SamSdkService,
  TranslationService,
} from '@icure/cardinal-prescription-be-angular';

@Component({
  selector: 'app-prescriptions',
  standalone: true,
  imports: [CommonModule, MedicationSearchComponent, PrescriptionModalComponent],
  template: `
    <cardinal-medication-search *ngIf="ready" [deliveryEnvironment]="'P'" (addPrescription)="onSelect($event)" />

    <cardinal-prescription-modal
      *ngIf="medication"
      [modalTitle]="'New prescription'"
      [medicationToPrescribe]="medication"
      [alternativeCheapMedications]="alternatives"
      (handleSubmit)="onSubmit($event)"
      (handleCancel)="medication = undefined" />

    <p>Prescriptions: {{ prescriptions.length }}</p>
  `,
})
export class PrescriptionsComponent implements OnInit {
  private samSdkService = inject(SamSdkService);
  private translationService = inject(TranslationService);
  private cdr = inject(ChangeDetectorRef);

  ready = false;
  medication?: MedicationType;
  alternatives: MedicationType[] = [];
  prescriptions: PrescribedMedicationType[] = [];

  async ngOnInit() {
    this.translationService.setLanguage('en'); // 'fr', 'nl', 'de' or 'en'

    const sdk = await CardinalBeSamSdk.initialize(
      undefined,
      'https://api.icure.cloud',
      new Credentials.UsernamePassword('your-email', 'your-authentication-token')
    );
    this.samSdkService.setSdk(sdk.sam);
    this.ready = true;
    this.cdr.markForCheck();
  }

  // The event contains the medicine and its cheaper alternatives
  onSelect([medication, alternatives]: [MedicationType, MedicationType[]]) {
    this.medication = medication;
    this.alternatives = alternatives;
  }

  onSubmit(newPrescriptions: PrescribedMedicationType[]) {
    this.prescriptions = [...this.prescriptions, ...newPrescriptions];
    this.medication = undefined;
  }
}
```

Use the email address of the healthcare professional and their authentication token. Do not commit these values.

For the complete flow (certificate, search, prescription, sending and printing), see [`home.component.ts`](src/app/home/home.component.ts) and [`home.component.html`](src/app/home/home.component.html) in the demo app.

## Components

All components are standalone: add them to the `imports` of your own component.

| Component                          | Selector                            | Purpose                                                 |
| ---------------------------------- | ----------------------------------- | ------------------------------------------------------- |
| `PractitionerCertificateComponent` | `cardinal-practitioner-certificate` | Saves the eHealth certificate and asks for its password |
| `MedicationSearchComponent`        | `cardinal-medication-search`        | Searches for medicines in SAM                           |
| `PrescriptionModalComponent`       | `cardinal-prescription-modal`       | Creates or modifies a prescription                      |
| `PrescriptionListComponent`        | `cardinal-prescription-list`        | Lists the prescriptions, with send and print buttons    |
| `PrintPrescriptionModalComponent`  | `cardinal-print-prescription-modal` | Shows a printable version of the sent prescriptions     |

### Certificate

```html
<cardinal-practitioner-certificate
  [hcp]="hcp"
  [certificateUploaded]="certificateUploaded"
  [certificateValid]="certificateValid"
  [errorWhileVerifyingCertificate]="errorMessage"
  (onUploadCertificate)="onUploadCertificate($event)" />
```

The component encrypts the certificate and saves it in the browser. The event contains the password: use it to [check the certificate](#fhcservice).

The library reads the prescriber's national number (SSIN) from the name of the certificate file. Keep the original name, which contains `SSIN=`.

### Medication search

```html
<cardinal-medication-search [deliveryEnvironment]="'P'" (addPrescription)="onSelect($event)" />
```

The values of `deliveryEnvironment` are `P` (public), `A` (ambulatory), `H` (hospital) and `R` (residential care).

### Create or modify a prescription

To create a prescription, pass `medicationToPrescribe`:

```html
<cardinal-prescription-modal
  [modalTitle]="'New prescription'"
  [medicationToPrescribe]="medication"
  [alternativeCheapMedications]="alternatives"
  [standardDosageContext]="{ ageInYears: 30, weightInKg: 70 }"
  (handleSubmit)="onSubmit($event)"
  (handleCancel)="onClose()" />
```

The `standardDosageContext` is optional. It selects the standard dosages for the age and weight of the patient.

To modify a prescription, pass `prescriptionToModify` instead:

```html
<cardinal-prescription-modal
  [modalTitle]="'Modify the prescription'"
  [prescriptionToModify]="prescription"
  (handleSubmit)="onSubmitModified($event)"
  (handleCancel)="onClose()" />
```

### Prescription list

```html
<cardinal-prescription-list
  [prescribedMedications]="prescriptions"
  [sending]="sending"
  [printing]="printing"
  (handleModifyPrescription)="onModify($event)"
  (handleDeletePrescription)="onDelete($event)"
  (sendPrescriptions)="onSend()"
  (printPrescriptions)="onPrint()"
  (sendAndPrintPrescriptions)="onSendAndPrint()" />
```

### Print

```html
<cardinal-print-prescription-modal
  [prescribedMedications]="prescriptions"
  [prescriber]="hcp"
  [patient]="patient"
  (onCloseModal)="onClosePrintModal()" />
```

Only sent prescriptions are printed.

## Services

| Service                                | Purpose                                                   |
| -------------------------------------- | --------------------------------------------------------- |
| `SamSdkService`                        | Holds the SAM connection and gives the SAM version        |
| `FhcService`                           | Checks the certificate and sends prescriptions to Recip-e |
| `IndexedDbTokenStoreService`           | Creates the token store that `FhcService` needs           |
| `UploadPractitionerCertificateService` | Saves and reads the certificate in the browser            |
| `TranslationService`                   | Sets the language and translates texts                    |

### FhcService

Check the certificate, then send a prescription:

```typescript
import { inject } from '@angular/core';
import { HealthcareParty, Patient } from '@icure/be-fhc-lite-api';
import {
  FhcService,
  IndexedDbTokenStoreService,
  PrescribedMedicationType,
  SamSdkService,
} from '@icure/cardinal-prescription-be-angular';

const FHC_URL = 'https://fhcacc.icure.cloud';
const vendor = { vendorName: 'Your company', vendorEmail: 'support@example.com', vendorPhone: '+3200000000' };
const samPackage = { packageName: 'test[test/1.0]-freehealth-connector', packageVersion: '1.0-freehealth-connector' };

export class PrescriptionSender {
  private fhcService = inject(FhcService);
  private samSdkService = inject(SamSdkService);
  private tokenStoreService = inject(IndexedDbTokenStoreService);

  async checkAndSend(hcp: HealthcareParty, patient: Patient, prescription: PrescribedMedicationType, password: string) {
    const db = await this.tokenStoreService.open();
    const tokenStore = this.tokenStoreService.getTokenStore(db);

    const validation = await this.fhcService.validateDecryptedCertificate(hcp, password, tokenStore, FHC_URL);
    if (!validation.status) throw new Error(validation.error?.en ?? 'The certificate is not valid');

    const samVersion = await this.samSdkService.getSamVersion();
    if (!samVersion) throw new Error('The SAM version is not available');

    const result = await this.fhcService.sendRecipe(
      FHC_URL,
      samVersion,
      vendor,
      samPackage,
      hcp,
      patient,
      prescription,
      password,
      tokenStore
    );
    return { ...prescription, rid: result[0]?.rid }; // The RID identifies the prescription in Recip-e
  }
}
```

The prescriber (`hcp`) needs an SSIN and a NIHII number.

## Run the demo

You need Node.js 20.11 or later (or 22 or later) and Yarn 4.

```bash
git clone https://github.com/icure/cardinal-prescription-angular.git
cd cardinal-prescription-angular
yarn install
```

In `src/app/home/home.component.ts`, write your own `practitionerCredentials`, and set your test `patient` and `hcp` (the prescriber). Do not commit these values.

Build the library, then start the demo:

```bash
yarn build cardinal-prescription-be-angular
yarn start
```

Open `http://localhost:4200`.

### Medicines to test with

| Case                                        | Medicines                                                                                   |
| ------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Commercialization or supply problems        | `Polydexa 10 mg/ml`, `Crestor`, `Cisplatine Teva 1 mg/ml inf. sol. (conc.) i.v. vial 50 ml` |
| Future commercialization                    | `Kaftrio`, `Increlex`                                                                       |
| Doping status                               | `Ultiva`, `Rapifen`                                                                         |
| Additional monitoring (black triangle), RMA | `Increlex`                                                                                  |

## Before going to production

- **Certification**: you need to pass the SAM and Recip-e certification to use this library in production. See the [SAM documentation](https://www.samportal.be/nl/sam/documentation).
- **FHC address**: use `https://fhcacc.icure.cloud` with an acceptance certificate, and `https://fhcprd.icure.cloud` with a production certificate.
- **Vendor details**: replace the test vendor and package values with your own.

## Development

| Command                                       | What it does                                 |
| --------------------------------------------- | -------------------------------------------- |
| `yarn build cardinal-prescription-be-angular` | Builds the library                           |
| `yarn dev`                                    | Rebuilds the library each time you change it |
| `yarn start`                                  | Starts the demo app                          |
| `yarn test:lib:headless`                      | Runs the library tests once                  |
| `yarn lint`                                   | Checks the code                              |

See [TESTING.md](TESTING.md) for more about the tests.

To publish a new version, change `version` in `projects/cardinal-prescription-be-angular/package.json`, then run:

```bash
yarn build cardinal-prescription-be-angular
cd dist/cardinal-prescription-be-angular
npm publish
```

## Related projects

- [cardinal-prescription-react](https://github.com/icure/cardinal-prescription-react): the React version
- [cardinal-prescription-svelte](https://github.com/icure/cardinal-prescription-svelte): the Svelte version
- [freehealth-connector](https://github.com/icure/freehealth-connector): the connector to the Belgian eHealth platform

## Help

- [Cardinal documentation](https://docs.icure.com/)
- [Discord community](https://discord.gg/eJzV864ahA)
- Bugs: [open an issue](https://github.com/icure/cardinal-prescription-angular/issues)
- Other questions: [contact@icure.com](mailto:contact@icure.com)

## License

MIT
