# TicketChain: Blockchain-Based Event Ticketing System

## Overview

TicketChain is a decentralized event ticketing and management platform built on the Stacks blockchain. It revolutionizes the ticketing industry by providing secure ticket creation, distribution, verification, and resale capabilities while eliminating intermediaries and preventing fraud through blockchain technology.

## Key Features

- **Decentralized Event Management**: Create and manage events directly on the blockchain
- **Secure Ticket Issuance**: Cryptographically authenticated tickets with unique validation codes
- **Built-in Resale Marketplace**: Secondary market with configurable price caps
- **Fraud Prevention**: Blockchain-verified ownership and authentication
- **Automated Payments**: Direct STX transfers between buyers and sellers
- **Attendance Tracking**: Check-in verification system for event organizers
- **Ticket Gifting**: Transfer tickets to other users without payment
- **Bulk Purchase Options**: Buy multiple tickets in single transactions

## Contract Architecture

### Data Structures

**Event Registry**
Stores complete event information including:
- Event creator/organizer
- Title and description
- Venue location
- Scheduled date
- Ticket pricing and capacity
- Resale permissions and limits
- Current sales count and active status

**Ticket Registry**
Tracks individual ticket records with:
- Current ticket holder
- Resale listing status and price
- Redemption and attendance status
- Ownership history

**Authentication Registry**
Maintains cryptographic validation codes for secure ticket verification.

**Attendee Inventory**
Quick-lookup mapping of all tickets owned by each user per event.

**Organizer Statistics**
Tracks total events created per organizer.

## Core Functions

### Event Management

#### register-new-event
Creates a new event with full validation.

**Parameters:**
- title-input: Event title (1-100 characters)
- description-input: Event description (1-500 characters)
- venue-input: Venue name (1-100 characters)
- scheduled-date: Block height when event occurs
- ticket-price: Price per ticket in microSTX
- maximum-capacity: Total tickets available
- resale-permitted: Enable/disable secondary market
- maximum-resale-price: Price cap for resales

**Returns:** Event identifier (uint)

**Validations:**
- Title, description, and venue must meet length requirements
- Scheduled date must be in the future
- Ticket price must be positive and within limits
- Capacity must be greater than zero

#### modify-event-details
Updates existing event information (organizer only).

**Parameters:**
- event-identifier: ID of event to modify
- title-input: Updated title
- description-input: Updated description
- venue-input: Updated venue
- scheduled-date: Updated date
- active-status: Enable/disable ticket sales
- resale-permitted: Updated resale policy
- maximum-resale-price: Updated price cap

**Access Control:** Event organizer only

#### disable-event
Deactivates an event to prevent further ticket sales.

**Parameters:**
- event-identifier: Event to deactivate

**Access Control:** Event organizer only

**Requirements:**
- Event must not have expired
- Only organizer can disable

### Ticket Purchasing

#### purchase-ticket
Purchases a single ticket with automatic payment processing.

**Parameters:**
- event-identifier: Event to purchase ticket for

**Returns:** Ticket identifier (uint)

**Process:**
1. Validates event is active and not sold out
2. Transfers STX from buyer to organizer
3. Creates ticket record with unique authentication code
4. Adds ticket to buyer's inventory

**Requirements:**
- Event must be active and not expired
- Tickets must be available
- Buyer must have sufficient STX

#### purchase-dual-tickets
Purchases two tickets in a single transaction.

**Parameters:**
- event-identifier: Event to purchase tickets for

**Returns:** List of two ticket identifiers

#### purchase-group-package
Purchases five tickets for group attendees.

**Parameters:**
- event-identifier: Event to purchase tickets for

**Returns:** List of five ticket identifiers

### Secondary Market

#### publish-resale-listing
Lists a ticket for resale on the secondary marketplace.

**Parameters:**
- event-identifier: Event identifier
- ticket-identifier: Ticket to sell
- resale-price: Asking price in microSTX

**Requirements:**
- Caller must own the ticket
- Event must allow resales
- Price must not exceed maximum resale price
- Ticket must not be used or checked in
- Event must not have expired

#### cancel-resale-listing
Removes a ticket from the resale marketplace.

**Parameters:**
- event-identifier: Event identifier
- ticket-identifier: Ticket to delist

**Access Control:** Ticket owner only

#### acquire-resale-ticket
Purchases a ticket from the secondary marketplace.

**Parameters:**
- event-identifier: Event identifier
- ticket-identifier: Ticket to purchase

**Process:**
1. Validates ticket is listed for resale
2. Transfers STX from buyer to current owner
3. Updates ticket ownership
4. Removes from seller's inventory
5. Adds to buyer's inventory

**Requirements:**
- Ticket must be listed for sale
- Buyer cannot be current owner
- Ticket must not be redeemed or checked in

### Ticket Management

#### gift-ticket
Transfers ticket ownership without payment.

**Parameters:**
- event-identifier: Event identifier
- ticket-identifier: Ticket to transfer
- recipient-address: New owner's address

**Requirements:**
- Caller must own the ticket
- Ticket must not be used or checked in
- Cannot transfer to self

#### authenticate-ticket
Validates ticket authenticity using cryptographic verification.

**Parameters:**
- event-identifier: Event identifier
- ticket-identifier: Ticket to authenticate
- authentication-code: 32-byte validation code

**Access Control:** Event organizer only

**Process:**
1. Verifies authentication code matches stored hash
2. Marks ticket as redeemed

#### record-attendance
Records attendee check-in at event entrance.

**Parameters:**
- event-identifier: Event identifier
- ticket-identifier: Ticket to check in

**Access Control:** Event organizer only

**Requirements:**
- Ticket must not already be checked in

### Query Functions

#### query-event-information
Retrieves complete event details.

**Parameters:**
- event-identifier: Event to query

**Returns:** Event data structure

#### query-ticket-information
Retrieves complete ticket details.

**Parameters:**
- event-identifier: Event identifier
- ticket-identifier: Ticket identifier

**Returns:** Ticket data structure

#### query-attendee-event-tickets
Retrieves all tickets owned by a user for a specific event.

**Parameters:**
- owner-address: User's principal
- event-identifier: Event identifier

**Returns:** List of ticket identifiers

#### confirm-ownership-validity
Verifies ticket ownership and validity status.

**Parameters:**
- event-identifier: Event identifier
- ticket-identifier: Ticket identifier
- claimed-owner: Principal to verify

**Returns:** Boolean indicating valid ownership

#### query-organizer-statistics
Retrieves total events created by an organizer.

**Parameters:**
- organizer-address: Organizer's principal

**Returns:** Total event count

#### calculate-remaining-tickets
Calculates remaining ticket availability for an event.

**Parameters:**
- event-identifier: Event identifier

**Returns:** Number of available tickets

#### confirm-authentication-code
Verifies if submitted authentication code matches stored code.

**Parameters:**
- event-identifier: Event identifier
- ticket-identifier: Ticket identifier
- submitted-code: Code to verify

**Returns:** Boolean indicating match

## Error Codes

- ERR-UNAUTHORIZED-ACCESS (100): Caller lacks permission
- ERR-EVENT-NOT-FOUND (101): Event does not exist
- ERR-TICKET-NOT-FOUND (102): Ticket does not exist
- ERR-EVENT-EXPIRED (103): Event date has passed
- ERR-INSUFFICIENT-PAYMENT (104): Payment amount too low
- ERR-TICKETS-SOLD-OUT (105): No tickets remaining
- ERR-TICKET-ALREADY-USED (106): Ticket has been redeemed
- ERR-EVENT-ALREADY-EXISTS (107): Event ID conflict
- ERR-INVALID-PRICE-RANGE (108): Price outside allowed range
- ERR-INVALID-DATE (109): Date validation failed
- ERR-INVALID-QUANTITY (110): Quantity validation failed
- ERR-NOT-AVAILABLE-FOR-SALE (111): Ticket not listed
- ERR-SELF-TRANSFER-PROHIBITED (112): Cannot transfer to self
- ERR-ALREADY-CHECKED-IN (113): Attendee already checked in
- ERR-INVALID-INPUT (114): Input validation failed

## Constants and Limits

- **maximum-ticket-price**: 1,000,000,000 microSTX
- **maximum-bulk-purchase**: 100 tickets
- **event-title-max-length**: 100 characters
- **event-description-max-length**: 500 characters
- **venue-name-max-length**: 100 characters
- **authentication-code-bytes**: 32 bytes

## Security Features

### Cryptographic Authentication
Each ticket receives a unique SHA-256 hash generated from event ID, ticket ID, and block height, ensuring tamper-proof verification.

### Access Control
- Only event organizers can modify events and verify tickets
- Only ticket owners can list tickets for resale or transfer them
- Self-transfers are prohibited to prevent accidents

### Fraud Prevention
- Tickets cannot be used after redemption
- Double check-in prevention
- Blockchain-verified ownership chain
- Immutable transaction history

## Use Cases

### For Event Organizers
- Create and manage events on-chain
- Set pricing and capacity limits
- Control resale permissions and price caps
- Verify tickets at event entrance
- Track attendance and sales

### For Attendees
- Purchase tickets directly from organizers
- Securely resell tickets on secondary market
- Gift tickets to friends
- Verify ticket authenticity
- Maintain digital ticket portfolio

### For Secondary Buyers
- Purchase verified authentic tickets
- Transparent pricing and ownership history
- No counterfeits or fraud risk
- Direct peer-to-peer transactions

## Integration Guide

### Creating an Event
```clarity
(contract-call? .ticketchain register-new-event
  "Concert Tour 2025"
  u"Amazing live performance"
  "Grand Arena"
  u1000000  ;; future block height
  u50000000  ;; 50 STX per ticket
  u500  ;; capacity
  true  ;; allow resale
  u75000000  ;; max resale 75 STX
)
```

### Purchasing Tickets
```clarity
(contract-call? .ticketchain purchase-ticket u1)
```

### Listing for Resale
```clarity
(contract-call? .ticketchain publish-resale-listing u1 u42 u60000000)
```

### Checking Ticket Validity
```clarity
(contract-call? .ticketchain confirm-ownership-validity u1 u42 'SP...)
```

## Best Practices

### For Organizers
- Set reasonable resale price caps to prevent scalping
- Enable resale to provide flexibility for attendees
- Regularly monitor ticket sales and availability
- Use authentication codes at event entrance
- Deactivate events only when necessary

### For Attendees
- Store authentication codes securely
- Verify event details before purchase
- List resales at fair market prices
- Transfer tickets only to trusted recipients
- Keep track of owned tickets per event