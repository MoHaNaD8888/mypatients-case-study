# MyPatients

I’m a medical intern and iOS developer. I built MyPatients independently to make it easier to find a patient file and review its diagnosis, operation details, and investigation images in one place. The app groups files by diagnosis so users can search and update them on iPhone.

## Implemented features

- Create, view, edit, and delete patient files. Record diagnosis, severity, clinic, and operation details where applicable.
- Search by name within a diagnosis group. Filter by age group and sort by age. Groups that support severity can also filter and sort by severity.
- Attach investigation images through the system photo picker or camera, then browse them from the patient file.

## Technical decisions

- **SwiftUI** drives the diagnosis grid, searchable lists, forms, and file details. The grid adapts to larger Dynamic Type sizes.
- **SwiftData** stores patient metadata. The editing form uses a separate draft to validate the name and age before saving and restore edited values if persistence fails.
- **PhotosUI, Photos, and UIKit** handle media. The app keeps Photos asset identifiers in the patient model and fetches the associated images for display.

## Engineering challenges

- **Keeping edits consistent.** A separate draft validates the name and normalizes age before persistence. If an edit fails to save, the draft logic restores the prior patient fields and attachment references.
- **Resolving image references.** Photos can return a subset of the requested assets. The viewer matches results by identifier and walks the saved identifiers to keep available images in the recorded order.

## Image storage limits

SwiftData stores Photos asset identifiers. The image files live in the device’s Photos library, and access depends on library permissions and asset availability. If an image is deleted or access changes, its reference can stay in the file while the image becomes unavailable. Moving the database to another device leaves the images behind. Removing an attachment leaves the original in Photos. A new camera image can also remain there if the subsequent record save fails. [Apple’s PhotoKit identifier guidance](https://developer.apple.com/videos/play/wwdc2021/10046/?time=483)

The case study presents an independent portfolio project with fictional records.

## Verification

The app targets iOS 26.6 and later. It built with Xcode 27.2, and all 10 existing Swift Testing tests passed on an isolated iOS 27.0 simulator. The tests use in-memory SwiftData stores and cover age handling and patient-model behavior.

## Screenshots and demo

The simulator captures use fictional patient records and synthetic investigation images. The demonstration uses original text badges in the diagnosis views.

[Watch the 28.13-second demo](media/mypatients-demo.mp4) to see diagnosis navigation, filtering and search, file creation, attachment and viewing, and a saved edit.

| Diagnosis categories | Populated patient list |
| --- | --- |
| ![Cases home screen with five categories](media/diagnosis-categories.png) | ![Lumbar Disc list with fictional patient files](media/patient-list.png) |

| Search and filtering | Completed Add Patient form |
| --- | --- |
| ![Name search narrowed to one match after filtering by severity](media/search-and-filter.png) | ![Completed fictional patient form with a synthetic attachment](media/add-patient-file.png) |

| Patient details and investigations | Investigation image viewer |
| --- | --- |
| ![Fictional patient details with two synthetic investigations](media/patient-file.png) | ![Image viewer displaying a labeled synthetic lumbar schematic](media/investigation-viewer.png) |
