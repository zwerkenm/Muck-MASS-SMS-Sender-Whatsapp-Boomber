# SMS Sender

A small Windows desktop application (VB.NET / WinForms, .NET Framework 4.8) for sending SMS messages in two ways:

- **Free SMS** through the [textbelt.com](https://textbelt.com) web API, using its free test key (one message per day).
- **GSM modem** through a USB/serial GSM modem connected to a COM port, using the [GSMComm](https://www.nuget.org/packages/GSMComm) library.

## Features

- Two-tab interface: *Free SMS* and *SMS Via GSM Modem*.
- Connects to a GSM modem on COM1–COM5 at 9600 baud, with a retry prompt if the modem is not available.
- Sends PDU-encoded messages through the modem, so non-ASCII text is supported.
- Shows clear status messages for the free API (sent, daily limit reached, invalid number, service down).

## Requirements

- Windows with **.NET Framework 4.8**
- **Visual Studio 2022** (or later) with the *.NET desktop development* workload, for building
- For modem sending: a GSM modem or phone with a SIM card, connected over a serial/COM port

## Getting Started

1. Clone the repository

2. Open `SMS Sender By MONSTERMC.sln` in Visual Studio.
3. Build the solution (`Ctrl+Shift+B`). The GSMComm DLLs are already included in `packages/`.
4. Run the project (`F5`), or find the built executable in `SMS Sender By MONSTERMC/bin/Debug/`.

## Usage

### Free SMS

1. Open the **Free SMS** tab.
2. Enter the phone number in international format, for example `+1xxxxxxxxxx`.
3. Type the message and click **Send**.

The free key allows one message per day. Messages are routed through a third-party service, so do not send sensitive content through it.

### GSM Modem

1. Open the **SMS Via GSM Modem** tab.
2. Select the COM port your modem uses and click **CONNECT**. The status label shows when the modem is ready.
3. Enter the recipient number and message, then click **SEND**.

If the connection fails, check that the modem is powered, the driver is installed, the port is correct, and no other program is using it.

## Limitations

- The free tier is limited to one message per day and depends on textbelt.com being available.
- The modem path has no delivery reporting and no message queue.
- COM ports are fixed to COM1–COM5 in the form.