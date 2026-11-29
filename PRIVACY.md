# Privacy Policy
Our Privacy Policy was created November 18, 2026 and last updated November 26, 2026.

This Privacy Policy describes Our policies and procedures on the collection, use, and disclosure of Your information when You use the Service and tells You about Your privacy rights and how the law protects You.

We process Personal Data as necessary to provide, maintain, secure, and improve the Service, in accordance with this Privacy Policy and applicable data protection laws.

FrontDesk does not sell Your Personal Data. We may disclose or provide access to Personal Data with trusted third-party service providers strictly when necessary to operate, maintain, secure, and improve the Service. These providers are only permitted to process such information for the purposes of providing services to FrontDesk and in accordance with applicable contractual and legal obligations.

## Interpretation and Definitions

### Interpretation

The words of which the initial letter is capitalized have meanings defined under the following conditions. The following definitions shall have the same meaning regardless of whether they appear in singular or plural.

### Definitions

For the purposes of this Privacy Policy:

- **User Account:** Refers to an individual account created to access or use the Service or any of its features.
- **Server Account:** Refers to a Server-specific configuration or record created when a Server integrates with or uses the Service.
- **Message Metadata:** Refers to limited metadata associated with messages transmitted through the Service. Message content may be temporarily processed in memory where necessary to transmit messages to a Server or Direct Message, or to process commands and other functionality explicitly requested by users. FrontDesk does not intentionally retain message content in its persistent databases or use it for purposes unrelated to providing the requested functionality.
- **Organization:** Refers to FrontDesk, operated by James Barr, hereinafter referred to as "FrontDesk", "We", "Us", or "Our".
- **Country:** Refers to the United States of America.
- **Data Controller:** Refers to the natural or legal person that determines the purposes and means of processing Personal Data. FrontDesk acts as a Data Controller where it independently determines such purposes and means.
- **Device:** Refers to any device capable of accessing the Service, including computers, mobile phones, and tablets.
- **Personal Data:** Refers to any information relating to an identified or identifiable individual.
- **Service:** Refers to the services provided or operated by FrontDesk, including but not limited to:
  - FrontDesk Bot for Yapin', LLC.
  - Associated APIs, integrations, and supporting infrastructure.
- **You:** means the individual accessing or using the Service, or the company, or other legal entity on behalf of which such individual is accessing or using the Service, as applicable.
- Under GDPR, You can be referred to as the Data Subject or as the User as you are the individual using the service.
- **Yapin' User ID:** a unique identifier assigned to a user by Yapin', used by FrontDesk to associate tickets, configurations, and interactions with the appropriate user.


## Collection and Use of Personal Data

### Types of Data Collected

1. User Data
- Yapin' User ID
- Maximum amount of simultaneously open Tickets permitted per-user across all Servers
- Active (selected) Ticket ID
- Creation timestamp (when You registered with FrontDesk)

2. Message Metadata
- Message ID
- Message timestamps
- Message channel ID
- Ticket ID, if applicable
- Whether the message is a direct or Server message
- Other message metadata

3. Server Configuration Data
- Yapin' Server ID
- Open and closed Ticket category IDs
- Maximum amount of panels
- Maximum amount of open tickets, per-user in that Server
- Automatic deletion timer during elapsed times of inactivity
- Configured channels & roles
- Ticket configuration & preferences
- Ticket Panel configurations
- Opened Tickets
- Creation timestamp (when You registered Your Server with FrontDesk)

4. Ticket Panel Data
- Yapin' Server ID
- Channel ID
- Message ID
- Configured titles, descriptions, colors, and thumbnail URLs

5. Ticket Data
- Ticket ID
- Ticket Opener ID (Yapin' User ID)
- Ticket Claimant ID (Yapin' User ID)
- Ticket status (open, claimed, closed)
- Server ID
- Channel ID
- Timestamps for creation & last activity

### Usage Data

**FrontDesk does not collect usage analytics, behavioral tracking data, or telemetry for analytical or advertising purposes.**

Certain operational timestamps may be automatically created or updated as part of the Service's normal functionality. For example, FrontDesk may update a Ticket's "last activity" timestamp when activity occurs within that Ticket.

These timestamps are used exclusively to support the operation, maintenance, and functionality of the Service, and are not used for user profiling, behavioral analytics, or advertising purposes.

## Data Retention & Deletion

FrontDesk retains Personal Data only for as long as necessary to provide the Service and fulfill the purposes described in this Privacy Policy, unless a longer retention period is required or permitted by applicable law.

**To delete Your User or Server's data, run `/privacy` in a server (or DMs if you only wish to delete Your User Account).**

The available deletion options and their respective effects will be presented through the command interface before deletion is initiated.

### Message Metadata Deletion

In order to delete message metadata associated to a Ticket, you must delete the Ticket channel itself. That will then cascadingly delete all Ticket-associated data.

### User Account Deletion

When a User Account is deleted from FrontDesk, all data associated with that account is permanently deleted from FrontDesk's active databases.

This includes, but is not limited to:

* User account information and associated identifiers
* Tickets associated with the user, regardless of their current status
    - To clarify, these Tickets are deleted by 1) wiping the data from the database and 2) deleting the Ticket channel itself so its past messages may not be read, as an effort to retain commitment to our privacy standards.
* Message metadata associated with the User Account or it's Tickets
* Ticket ownership and claimant information
* Other records that are directly associated with the deleted User Account

### Server Deletion

When a Server Account is deleted from FrontDesk, all data associated with that Server is permanently deleted from the FrontDesk's active databases.

This includes, but is not limited to:
* Server configuration and preferences
* Ticket Panel configurations
    - Channel and category deletion is performed through the underlying platform's API. Although FrontDesk will make reasonable efforts to delete all associated resources, deletion may occasionally fail due to platform outages, permission restrictions, API errors, or other circumstances outside FrontDesk's control. Where deletion fails, the affected resources may require manual intervention.
* Open, claimed, and closed tickets associated with the Server
    - Associated ticket channels will also be submitted for deletion through the underlying platform's API. This is intended to prevent continued access to historical ticket conversations through those channels. FrontDesk cannot guarantee the removal of copies independently retained by the platform or other users.
* Associated message metadata
* Ticket ownership and claimant information associated with the Server

### Scope of Deletion

FrontDesk intends to remove all information associated with the deleted Account or Server, rather than simply disabling access to that information.

Where information is stored by a third-party service on behalf of FrontDesk, deletion requests will be handled in accordance with applicable contractual obligations and data protection requirements.

FrontDesk does not intentionally retain deleted Account or Server Data for continued Service operation.

## How We Use Your Personal Data

1. **User Identification:** We use User Data to associate Tickets with their respective User Accounts, enforce per-user ticket limits, and maintain records associated with a User Account.
2. **Ticket Management:** We use Ticket Data and relevant Message Metadata to create, track, claim, manage, and close Tickets.
3. **Server Configuration:** We use Server Configuration Data to maintain server-specific settings and preferences, manage Tickets and ticket panels, and provide server-specific features, including premium services where applicable.
4. **Message Metadata:** We use relevant Message Metadata to identify and manage messages involved in FrontDesk operations, such as messages associated with Tickets. FrontDesk does not monitor or track messages unrelated to its operation.
5. **Inactivity Management:** We use Ticket activity timestamps to determine whether a Ticket meets the criteria for automatic deletion under the inactivity settings configured for the Server. Inactivity checks are performed periodically according to FrontDesk's configured schedule.
6. **Service Security:** We may use relevant information to enforce service rules, investigate abuse, restrict access, or ban User Accounts when necessary to protect FrontDesk and its users. Security investigations may involve server-level information and operational records. FrontDesk does not routinely inspect the contents of its active database data models as part of server-focused security investigations.

## Children's and Teenagers' Privacy

FrontDesk is a general-audience Service and is not intended for individuals under the age of 13. You must be at least 13 years old to access or use the Service, consistent with Yapin's minimum age requirement and FrontDesk's Terms of Service.

FrontDesk does not intentionally request or collect users' dates of birth or other age-verification information as part of its ordinary functionality.

If FrontDesk becomes aware that it has collected Personal Data from an individual under the age of 13, FrontDesk will take appropriate steps to restrict access to the Service and delete the associated Personal Data, unless retention is required by law.

Where FrontDesk becomes aware that it collects Personal Data from children or teenagers in circumstances covered by applicable children's privacy laws, it will provide the notices, obtain the consent, and honor the rights required by those laws.

Parents, guardians, and affected users may contact FrontDesk through the Contact Information section regarding Personal Data associated with a child or teenager.

# Third-Party Services & Disclosures

1. **Hosting Provider:** FrontDesk will not publicly share it's hosting provider for security purposes. However, the Hosting Provider serves the purpose of running FrontDesk's bot and any other associated applications.
2. **Platform/API Providers:** FrontDesk currently only communicates with the Yapin' API in order to run the FrontDesk bot.
3. **Payment Processors:** FrontDesk does not currently offer paid services or process payments. If payment functionality is introduced in the future, this Privacy Policy will be updated to describe the relevant payment processing practices before those features are made available.

# Contact Information
In order to contact Us, you may go through the following channels:
- Our [Yapin' Support Server](), the fastest way to go about this. Create a Support Ticket
- Email: asciidude@proton.me