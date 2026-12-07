# Osysharp.MailingLists

Mailing lists any app can keep — a newsletter, an offers list, a changelog — done the way the law and the inbox
providers expect:

- **Double opt-in.** Signing up makes an address *waiting*; the owner of the mailbox confirms it from a mail, and
  nothing goes to it before they do. Typing someone else's address costs them one mail they can ignore — and at most
  one an hour.
- **Consent is a record, word for word.** Every join, confirmation and departure is a row: when, where (`"footer"`,
  `"checkout"`, `"account"`, `"unsubscribe link"`) and the exact words beside the box they ticked. That is what a
  data-protection authority asks for, and what nobody can reconstruct afterwards.
- **Links, no sign-in.** Every mail carries its reader's own link — to a page that shows which lists they are on, with
  a switch for each — and the one-click `List-Unsubscribe` / `List-Unsubscribe-Post` headers Gmail and Yahoo require on
  bulk mail. The links are platform **grants** (`ListReaderLink`, `ListConfirmation`): signed with the app's own key,
  one reader each, one purpose each (a confirm link cannot unsubscribe, a forged or edited one does nothing), checked by
  the platform before the page opens or the kit runs, and taken back when the reader is erased. What they ask for is
  done by the reader's own workflow, so a visitor holding one changes that one reader and nothing else.
- **Bounces and complaints stop an address.** Tell the kit what the mail provider's webhook said (`ListSubscriber.StopAddress`) and
  nothing is sent there again until its owner confirms it afresh.
- **Sending through your own outbox.** A campaign goes out one mail per confirmed reader through the app's outbox —
  retried there — each with its own way out, and a send run twice mails nobody twice.
- **Export and erasure.** Staff download a list as CSV (with each reader's consent), and erase a reader: address,
  name, lists, consents and what was sent to them.

## Use it

```osy
// app.osy
use Osysharp.MailingLists@1;
```

```osy
// model/lists.osy
app.MailingLists = new MailingListSetup {
  Lists = [ new ListInfo { Key = "letter", Name = "The monthly letter", Description = "New things, once a month." } ],
  Brand = "Acme", Address = "1 Main St, Springfield",
  Mailer = new AcmeListMailer(),               // hands each mail to your outbox — see below
};

// Who runs the lists, and which address is a signed-in reader's own, are yours to say — the kit cannot name your roles
// or your principal. One line each; unanswered, nobody runs the lists and no account reads an address.
policy RunsMailingLists => IsStaff;
policy OwnsListAddress(string email) => email == user.Email;
```

```osy
// the outbox: one row per mail, delivered (and retried) by your own workflow
public class AcmeListMailer : ListMailer {
  public override void Send(ListMailOut mail) {
    // mail.To, mail.Mail (subject, HTML, text), mail.Unsubscribe (the one-click address, "" for a confirmation),
    // mail.Key (the same mail handed over twice has the same key)
  }
}
```

With Resend, send the one-click pair with the mail: `Headers = EmailMessage.ListUnsubscribeHeaders(mail.Unsubscribe)`.

```osy
// the pages the mails link to — the paths are MailingListSetup's, change them there. The parameters are the kit's
// grants, so a link that does not check out never opens the page: the visitor gets InvalidLinkSurface instead.
[Route("/newsletter/confirm/{link}")] [AllowAnonymous] component Confirm(ListConfirmation link) { render { ListConfirm(link); } }
[Route("/newsletter/{link}")] [AllowAnonymous] component Preferences(ListReaderLink link) { render { ListPreferences(link); } }
[Route("/newsletter/link-gone")] [AllowAnonymous] component LinkGone() { render { Text("That link has run out."); } }
app.Ui = new AppUi { InvalidLinkSurface = LinkGone };

// the one-click unsubscribe a mail client POSTs (RFC 8058) — an API route of yours:
new RestApi("Lists") { Route = "lists", Auth = new ApiAuth { Anonymous = true },
  Endpoints = [ new Endpoint(OneClickUnsubscribe) { Method = HttpMethod.Post, Path = "/leave/{list}/{link}", Raw = true } ] }
```

Components: `ListSignupForm(listKey, words, source:)` (a form; the words beside the button are what is recorded),
`ListConfirm(link)`, `ListPreferences(link)` (the reader's address and a switch per list), `ListChoices(email)` (a
signed-in reader's switches) and
`DeskMailingLists()` (staff: counts, readers, CSV, erase).

From code: `MailingList.SignUp(email, listKey, source, words)`, `ListSubscriber.ConfirmByLink(ListConfirmation link)`,
`ListSubscriber.ChoicesByLink(ListReaderLink link)`, `ListSubscriber.AddressByLink(link)`, `ListSubscriber.LeaveByLink(link, listKey)`, `ListSubscriber.JoinByLink(link,
listKey, words)`, `ListSubscriber.OneClickUnsubscribe(link, listKey)`, `reader.PreferencesLink()` / `reader.OneClickLink(listKey)`
(the URLs a mail carries), `ListSubscriber.ChoicesFor(email)`, `ListSubscriber.ChooseList(email,
listKey, on, source, words)`; for staff `ListSubscriber.OnList(listKey)`, `ListSummary.OfEveryList()`, `ReaderRow.OnList(listKey)`,
`ListSubscriber.ExportCsv(listKey)`, `ListSubscriber.RecordOf(email)`, `ListSubscriber.EraseAddress(email)`, `reader.StopMailing(why)`; for the webhook
`ListSubscriber.StopAddress(email, complained, detail)`; and to send, derive from `ListCampaign` and call `ListCampaign.SendToList(campaign,
listKey)`.

## How it is built

`ListSubscriber` is one row per address, whose `State` belongs to `SubscriberLifecycle` (waiting → confirmed ↔
stopped, erased). Every change from outside the app — a confirm or unsubscribe link, the provider's word — is
**deposited into that workflow by id or address** (`[CorrelateOn]`), whose body writes as the app: so no write can be
aimed at a row. A reader's link READS exactly one thing — its reader and that reader's memberships (`allow read by
ListReaderLink`), which is what lets the preferences page show where they stand. A sign-up arrives through `ListSignup`, a door any visitor may
open and nobody reads back, handled by its own workflow — which is why "already subscribed" is never said to a
stranger. `ListDelivery` (one row per campaign and reader, unique) is what makes a send safe to repeat.

The kit grants no reader of its own beyond the signed links: staff and signed-in readers come in through the app's two
answers (`RunsMailingLists`, `OwnsListAddress`). Every table is `[Authority(Extensible)]`, so an app may add finer
`partial entity` grants of its own on top.

## Examples

Taken from this package's own tests, which compile and run on every release.

```osy
using Osysharp.MailingLists;

[Test(People)]
void the_desk_reads_the_same_however_many_readers_a_list_has() {
  MoreReaders("two", 2);
  AskTheDesk();   // the first asking sets up what every later one reuses — not what this compares
  var two = AskTheDesk();
  MoreReaders("six", 4);
  var six = AskTheDesk();
  Log.Information("Readers: " + two.Readers + " / " + six.Readers + " statements; counts: " + two.CountsRows + " / "
                  + six.CountsRows + " rows; export: " + two.Export + " / " + six.Export + " statements, two readers / six");
  Assert.Equal(2, two.Rows.Count);
  Assert.Equal(6, six.Rows.Count);
  Assert.True(six.Rows.All(r => r.Lists != ""));                              // each still names its list
  Assert.Equal(6, six.Lists.Single(l => l.Key == "letter").Readers);
  Assert.Contains("six4@example.test", six.Csv);
  runas (Desk) { Assert.Equal(3, ReaderRow.OnList("letter", 3).Count); }      // the desk reads a page, newest first
  Assert.Equal(two.Readers, six.Readers);
  Assert.Equal(two.CountsRows, six.CountsRows);
  Assert.Equal(two.Export, six.Export);
}
```

From [`tests/cost.test.osy`](tests/cost.test.osy).

```osy
using Osysharp.MailingLists;
using Osysharp.Workflow;
using Osysharp.Csv;

[Test(People)]
void a_signup_waits_for_its_owner_to_confirm_it_from_the_mailbox() {
  Assert.Equal("", MailingList.SignUp("  Maja@Example.TEST ", "letter", "footer", Words, "Maja"));   // a visitor, signed out
  Assert.Equal(SubscriberState.Pending, StateOf("maja@example.test"));
  runas (Desk) { Assert.Equal(0, ListSubscriber.OnList("letter").Count); }                  // nothing goes to it yet

  var mails = MailsTo("maja@example.test");
  Assert.Equal(1, mails.Count);
  Assert.Equal("Confirm your subscription to the monthly letter", mails[0].Subject);
  Assert.Null(mails[0].ListUnsubscribe);                                        // a confirmation is not list mail

  Assert.Equal("", ListSubscriber.ConfirmByLink(ListConfirmation.From(LinkToken(mails[0].Text, "/newsletter/confirm/"))));
  runas (Desk) {
    var confirmed = ListSubscriber.Single(s => s.Email == "maja@example.test");
    Assert.Equal(SubscriberState.Confirmed, confirmed.State);
    Assert.NotNull(confirmed.ConfirmedAt);
    Assert.Equal(1, ListSubscriber.OnList("letter").Count);
    // The consent, word for word, where it was given — and the confirmation that proves the mailbox is theirs.
    var given = ListConsent.Single(c => c.Subscriber == confirmed && c.Kind == ConsentKind.Given);
    Assert.Equal(Words, given.Words);
    Assert.Equal("footer", given.Source);
    Assert.Equal("letter", given.List!.Key);
    Assert.Equal(1, ListConsent.Count(c => c.Subscriber == confirmed && c.Kind == ConsentKind.Confirmed));
  }
}
```

From [`tests/lists.test.osy`](tests/lists.test.osy).

```osy
using Osysharp.MailingLists;
using Osysharp.Workflow;
using Osysharp.Csv;

[Test(People)]
void signing_up_again_answers_the_same_and_does_not_flood_the_mailbox() {
  Confirmed("maja@example.test");
  // Already on the list — a stranger typing her address is told exactly what they would be told for a new one.
  Assert.Equal("", MailingList.SignUp("maja@example.test", "letter", "footer", Words));
  Assert.Equal(1, MailsTo("maja@example.test").Count);                          // no second mail to a confirmed reader

  Assert.Equal("", MailingList.SignUp("ines@example.test", "letter", "footer", Words));
  Assert.Equal("", MailingList.SignUp("ines@example.test", "letter", "footer", Words));
  Assert.Equal("", MailingList.SignUp("ines@example.test", "offers", "footer", "Yes — offers too."));
  Assert.Equal(1, MailsTo("ines@example.test").Count);                          // one confirmation an hour, at most
  Assert.Contains("That does not look like an email address", MailingList.SignUp("not an address", "letter", "footer", Words));
}
```

From [`tests/lists.test.osy`](tests/lists.test.osy).

## Learn more

- [The Osysharp.MailingLists reference](https://osysharp.com/reference/ui/mailing-lists-kit/)
- [Osysharp.MailingLists in the package catalogue](https://osysharp.com/packages/#osysharp-mailinglists)
- [The Osy# reference](https://osysharp.com/reference/) — the language, the runtime and every kit
- [`llms-full.txt`](https://osysharp.com/llms-full.txt) — the whole reference and specification as one Markdown file, for a coding agent

## Licence

MIT — see [`LICENSE`](LICENSE).
