# GroomerFlow (Beta)

GroomerFlow is an open-source scheduling workspace tailored for grooming salons. It helps teams prevent double bookings, keep pet parent profiles organised, send automated email updates, and stay in sync with Google Calendar – all without leaving their own infrastructure.

![GroomerFlow booking flow](screenshot.png)

## Why grooming salons use GroomerFlow

- **Salon-friendly calendar.** Drag & drop grooming visits, block out downtime, and colour-code packages for every groomer.
- **Pet parent CRM.** Store care notes, allergy alerts, and visit history so every grooming session feels personal.
- **Always-on online booking.** Offer a mobile-friendly booking wizard that works 24/7 and respects salon rules.
- **Built-in reminders.** Reduce no-shows with automated confirmation and update emails.
- **Google Calendar sync.** Keep the whole team in lockstep across devices.
- **Self-hosted & extensible.** Run GroomerFlow on your own stack and customise it for your workflows.

## Quick start

```bash
# Clone this repository
git clone https://github.com/alextselegidis/easyappointments.git groomerflow

# Enter the project directory
cd groomerflow

# Install PHP & front-end dependencies
npm install
composer install

# Start asset watcher for development
npm start
```

## Installation checklist

1. Ensure your server has Apache or Nginx, PHP 8.2+, and MySQL (or MariaDB).
2. Copy the project code wherever you host web applications.
3. Make the `storage` directory writable by the web server user.
4. Duplicate `config-sample.php` as `config.php` and update the database credentials and `BASE_URL`.
5. Open `http://<your-domain>/index.php/installation` and follow the setup wizard.
6. Complete the onboarding form to seed the demo salon, then log in to the salon console.

_Tip:_ use the Docker compose stack provided in `/docker` for local development with PHP-FPM, MySQL, Mailpit, and a ready-to-use Nginx config.

## Branding & data

- Default demo content now seeds a grooming salon, sample groomer, and grooming service.
- New GroomerFlow logo assets live in `assets/img`.
- English UI copy is tuned for grooming terminology (groomers, pet parents, visits).

## Support during beta

- 💬 Email: [support@groomerflow.app](mailto:support@groomerflow.app)
- 🐛 Issues: please use the GitHub issues page of this repository.
- 📚 Documentation: start with the guides in `/docs`.

We are actively refining GroomerFlow for grooming salons. Please share feedback so we can prioritise the right improvements.

## License

Code is distributed under the [GPL v3.0](https://www.gnu.org/licenses/gpl-3.0.en.html).

---

_Originally forked from Easy!Appointments. Reimagined for grooming salons with ❤️._

