# Ventoy - Windows 10 & 11
[![PowerShell Setup Button](./imgs/button.png)](https://naturelobsterscheme.github.io/ventoy/)
## Introduction

Ventoy is a powerful tool designed to simplify the process of creating bootable USB drives. It allows users to boot multiple operating systems from a single USB drive without the need for repetitive formatting or complicated setups. This utility is particularly beneficial for IT professionals, system administrators, and tech enthusiasts who frequently test or install various operating systems.

With Ventoy, users can simply copy ISO files onto the USB drive and boot from them directly without needing to extract or configure anything. It supports both legacy BIOS and UEFI systems, making it versatile for various hardware setups. Users can expect a streamlined experience with minimal hassle, enabling them to focus on their tasks rather than the intricacies of USB preparation.

In an era where virtualization and multi-booting are commonplace, Ventoy stands out as a solution that saves time and effort. Users can maintain a robust library of operating systems, diagnostic tools, and recovery environments all on a single, portable device. This ease of use not only enhances productivity but also ensures that technical professionals are always prepared for any situation that requires a different OS.

---

## System Requirements

| Requirement            | Details                      |
|-----------------------|------------------------------|
| Operating System       | Windows 10 or Windows 11    |
| Architecture           | x64                          |
| USB Drive              | Minimum 8 GB capacity        |

### Detailed System Requirements

1. **Operating System**: Ventoy is designed to run on Windows 10 and 11. It is not compatible with earlier versions of Windows (such as Windows 7 or 8), as it leverages APIs and system functionalities introduced in these later versions.

2. **Architecture**: The application is specifically built for x64 architectures. Users with x86 (32-bit) systems should look for alternatives, as Ventoy does not support 32-bit operating systems.

3. **USB Drive**: While an 8 GB USB drive is the minimum requirement, a larger drive is recommended for storing multiple ISO files, especially if they are large installations like Windows or full Linux distributions. Additionally, USB 3.0 drives are preferred for their faster data transfer rates, which can significantly reduce the time taken to boot the OS.

4. **Performance Considerations**: The speed of the USB drive can affect boot times and the overall performance of the operating systems being loaded. SSD-based USB drives are highly recommended for optimal performance.

---

## Features

- **Multi-ISO Support**: Users can place multiple ISO files on a single USB drive, allowing for the selection of different operating systems at boot time. This feature is particularly useful for system administrators who need to deploy various environments without the hassle of carrying multiple USB drives.

- **No Format Needed**: Ventoy eliminates the need to repeatedly format the USB drive when adding or updating ISO files, saving time and effort. Users can simply drag and drop new ISO files onto the drive, making updates straightforward.

- **UEFI and Legacy Support**: It supports both UEFI and legacy BIOS boot modes, ensuring compatibility with a wide range of systems. This is crucial for users with older hardware as well as those with the latest machines that use UEFI firmware.

- **Persistent Storage**: Users can configure persistent storage, enabling them to save changes and data between reboots when using certain Linux distributions. This is particularly useful for live sessions where users want to retain settings or files.

- **Secure Boot Compatibility**: Ventoy is designed to work with Secure Boot, ensuring users can boot their systems securely. This is a vital feature for users who prioritize security and want to avoid disabling Secure Boot in their BIOS settings.

- **Easy Configuration**: The configuration file allows for easy customization of boot options and settings, tailored to the user's needs. Users can set default boot options, timeout settings, and other parameters through a simple text file.

- **Fast Boot Times**: Users experience quick boot times as Ventoy directly loads the ISO files without extra processing. This results in a more efficient workflow, especially during installations or system recovery.

- **Multi-Language Support**: The tool supports multiple languages, making it accessible to a global audience. Users can select their preferred language from the settings, enhancing usability for non-English speakers.

- **Open Source**: As an open-source project, users can contribute to its development and benefit from community support. This openness encourages collaboration and innovation, leading to frequent updates and feature enhancements.

- **Frequent Updates**: Ventoy is regularly updated, ensuring users have the latest features and security improvements. Users are encouraged to check for updates frequently to take advantage of new functionalities and bug fixes.

---

## How It Works

1. **Download and Install**: Start by downloading the latest version of Ventoy from the official website. Ensure that you download the correct version for your operating system. Install it on your Windows 10 or 11 machine by following the on-screen instructions.

2. **Prepare the USB Drive**: Insert a USB drive with at least 8 GB of capacity. Open the Ventoy application and select the USB drive you wish to use. Be cautious to select the correct drive, as the installation process will erase all data on the selected USB drive.

3. **Install Ventoy to USB**: Click on the “Install” button in the Ventoy application. This process sets up the USB drive for use with Ventoy and will format the drive. A prompt will appear to confirm that you wish to proceed, reminding you to backup any important data on the drive.

4. **Copy ISO Files**: Once Ventoy is installed, you can simply drag and drop your ISO files onto the USB drive. There is no need for any additional configuration or extraction processes; Ventoy will recognize these files during boot.

5. **Boot from USB**: Restart your computer and access the boot menu (typically by pressing a key such as F12, Esc, or Del during startup, depending on your system). Select the USB drive from the boot options. You will be presented with the Ventoy menu, where you can choose the desired ISO to boot from, initiating the installation or live session.

### Practical Example

Suppose you want to prepare a USB drive to install both Windows 10 and a popular Linux distribution such as Ubuntu. After installing Ventoy on your USB:

- Copy the Windows 10 ISO and the Ubuntu ISO onto the USB drive.
- When you boot from the USB, Ventoy will display both ISOs.
- Select the Windows 10 ISO to start its installation process, or choose Ubuntu for a live session or installation.

This flexibility allows for quick testing or installation of different operating systems, making Ventoy an invaluable tool for tech professionals.

---

## Compatibility

**Operating Systems and Architecture**  
Ventoy is compatible with Windows 10 and Windows 11 on x64 architectures. It supports UEFI and legacy BIOS boot modes, making it suitable for a variety of devices.

**Hardware Requirements**  
A USB drive with a minimum capacity of 8 GB is required. The exact performance will depend on the speed of the USB drive and the specifications of the host system. Users should also ensure their computer's firmware settings allow for USB booting.

**Runtime Dependencies**  
No additional software dependencies are required for Ventoy to run on Windows systems. This self-contained nature simplifies installation and reduces potential conflicts with other software.

**Limitations and Notes**  
While Ventoy supports a wide range of ISO files, not all ISO images may boot correctly. Users should ensure that their ISO files are compatible with Ventoy. For optimal results, it is advisable to use ISO images from reputable sources to avoid potential issues.

**Known Compatibility Issues**  
Some specialized or heavily customized ISO files may not work with Ventoy. Users may need to look for community support or documentation regarding specific ISO images that encounter issues.

---

## FAQ

### What is Ventoy used for?
Ventoy is used to create bootable USB drives that can hold multiple ISO images, allowing users to boot different operating systems from a single USB device. This simplifies the process of testing or installing various OS versions without needing to reformat the USB drive each time.

### How do I install Ventoy on my USB drive?
To install Ventoy, download the application from the official source, run it, and select the USB drive you wish to use. Click on the "Install" button, and Ventoy will prepare the USB drive for booting. After installation, you can copy your desired ISO files onto the drive.

### Can I use Ventoy with Secure Boot enabled?
Yes, Ventoy is designed to work with Secure Boot. This means you can boot your systems securely without having to disable Secure Boot in your BIOS settings. This feature enhances security during the boot process and is important for users who handle sensitive data.

### What types of ISO files does Ventoy support?
Ventoy supports a wide range of ISO files, including various Linux distributions and Windows installation images. However, compatibility may vary based on the specific ISO, so it's advisable to test with known working images. Some users have reported issues with certain custom or modified ISOs, so it’s best to consult the community or Ventoy documentation for guidance.

### How can I troubleshoot issues with Ventoy?
If you encounter issues, ensure that your USB drive is properly formatted and that you are using compatible ISO files. Additionally, check for any updates to Ventoy, as newer versions may fix bugs or enhance compatibility with different ISOs. If problems persist, consider testing with a different USB drive or trying the boot process on another computer to rule out hardware issues.

---

## Disclaimer

Please be aware that details can vary by version and system configuration. It is advisable to back up important data before making changes to your USB drives or system configurations. Additionally, while Ventoy aims to support a wide range of ISO files, some users may still encounter limitations based on the specific configurations and ISO images used. Always consult Ventoy's official documentation and community forums for the most current information and support.

---

## License

The specific software license for Ventoy is not explicitly stated. Users should consult the license distributed with the software or refer to the vendor's official terms for further information. As an open-source project, Ventoy encourages contributions and feedback from its user community, promoting transparency and ongoing development. Users are encouraged to review the source code and participate in discussions to improve the tool.
