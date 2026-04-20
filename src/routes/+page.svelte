<script lang="ts">
  import {
    Alert,
    ThemeProvider,
    Accordion,
    AccordionItem,
    Avatar,
    Badge,
    Banner,
    ButtonGroup,
    Breadcrumb,
    BreadcrumbItem,
    Button,
    Card,
    GradientButton,
    Carousel,
    Controls,
    CarouselIndicators,
    Clipboard,
    DarkMode,
    Datepicker,
    Modal,
    Thumbnails,
    Footer,
    FooterCopyright,
    FooterLinkGroup,
    FooterLink,
    KanbanBoard,
    Kbd,
    Listgroup,
  } from "s-ui";
  import { slide } from "svelte/transition";
  let buttons = [
    { name: "Profile", mycustomfield: "data1", current: true },
    { name: "Settings", mycustomfield: "data2" },
    { name: "Messages", mycustomfield: "data3" },
    {
      name: "Download",
      mycustomfield: "data4",
      disabled: false,
      attrs: { type: "submit" },
    },
  ];
  let columns = $state([
    {
      id: 1,
      title: "Column 1",
      cards: [
        { id: "1", title: "Card 1" },
        { id: "2", title: "Card 2" },
        { id: "3", title: "Card 3" },
        { id: "4", title: "Card 4" },
        { id: "5", title: "Card 5" },
        { id: "6", title: "Card 6" },
        { id: "7", title: "Card 7" },
        { id: "8", title: "Card 8" },
      ],
    },
    {
      id: 2,
      title: "Column 2",
      cards: [
        { id: "9", title: "Card 9" },
        { id: "10", title: "Card 10" },
        { id: "11", title: "Card 11" },
        { id: "12", title: "Card 12" },
        { id: "13", title: "Card 13" },
        { id: "14", title: "Card 14" },
        { id: "15", title: "Card 15" },
        { id: "16", title: "Card 16" },
      ],
    },
  ]);
  let popupModal = $state(false);
  let selectedDate = $state<Date | undefined>(undefined);
  let dateRange: { from: Date | undefined; to: Date | undefined } = $state({
    from: undefined,
    to: undefined,
  });
  let theme = {
    alert: "text-sm p-3 gap-3",
  };
  const images = [
    {
      alt: "Cosmic timetraveler",
      src: "https://flowbite-svelte.com/images/carousel/cosmic-timetraveler-pYyOZ8q7AII-unsplash.webp",
      title: "cosmic-timetraveler-pYyOZ8q7AII-unsplash.com",
    },
    {
      alt: "Cosmic timetraveler",
      src: "https://flowbite-svelte.com/images/carousel/sergey-pesterev-tMvuB9se2uQ-unsplash.webp",
      title: "cosmic-timetraveler-pYyOZ8q7AII-unsplash.com",
    },
  ];
  let value = $state("Hello Svelte UI");
  let index = $state(0);
  let success = $state(false);
</script>

<div class="flex flex-col gap-4 p-8">
  <ThemeProvider {theme}>
    <Alert color="blue" alertStatus={false} border={true}>
      <div class="flex items-center gap-2">
        <svg
          fill="currentColor"
          aria-hidden="true"
          width="1em"
          height="1em"
          viewBox="0 0 20 20"
          xmlns="http://www.w3.org/2000/svg"
          ><path
            d="M18 10a8 8 0 1 0-16 0 8 8 0 0 0 16 0ZM9.5 8.91a.5.5 0 0 1 1 0V13.6a.5.5 0 0 1-1 0V8.9Zm-.25-2.16a.75.75 0 1 1 1.5 0 .75.75 0 0 1-1.5 0Z"
            fill="currentColor"
          ></path>
        </svg>
        <p>
          Message providing information to the user with actionable insights.
        </p>
        <Button></Button>
      </div>
    </Alert>
    <Accordion>
      <AccordionItem>
        {#snippet header()}My Header 1{/snippet}
        hello
      </AccordionItem>
      <AccordionItem>
        {#snippet header()}My Header Mehraz{/snippet}
        mehraz
      </AccordionItem>
      <AccordionItem>
        {#snippet header()}My Header 1{/snippet}
        hello
      </AccordionItem>
      <AccordionItem>
        {#snippet header()}My Header 1{/snippet}
        hello
      </AccordionItem>
    </Accordion>
    <Avatar src="https://flowbite.com/docs/images/people/profile-picture-5.jpg"
    ></Avatar>
    <div>
      <Badge dismissable>Dismissable</Badge>
      <Badge
        color="blue"
        rounded
        size="md"
        href="https://www.google.com"
        classes={{ linkClass: "text-green-500" }}
        dismissable={true}>Default</Badge
      >
      <Badge color="cyan">Gray</Badge>
      <Badge color="red">Red</Badge>
      <Badge color="green">Green</Badge>
      <Badge color="yellow">Yellow</Badge>
      <Badge color="indigo">Indigo</Badge>
      <Badge color="purple">Purple</Badge>
      <Badge color="pink">Pink</Badge>
    </div>
    <h1>banner</h1>
    <Banner class="absolute" color>
      <p
        class="me-8 flex items-center text-sm font-normal text-gray-500 md:me-0 dark:text-gray-400"
      >
        <span
          class="me-3 inline-flex rounded-full bg-gray-200 p-1 dark:bg-gray-600"
        >
          <span class="sr-only">Light bulb</span>
        </span>
        <span>
          New brand identity has been launched for the <a
            href="https://flowbite.com"
            class="inline font-medium text-primary-600 underline decoration-solid decoration-2 underline-offset-2 hover:no-underline dark:text-primary-500 dark:decoration-1"
          >
            Flowbite Library
          </a>
        </span>
      </p>
    </Banner>
    <div>
      <h1>breadcrumb</h1>
      <Breadcrumb classes={{ list: "text-red-500" }} solid={true}>
        <BreadcrumbItem href="/" home>Home</BreadcrumbItem>
        <BreadcrumbItem href="/settings">Settings</BreadcrumbItem>
        <BreadcrumbItem>Profile</BreadcrumbItem>
      </Breadcrumb>

      <ButtonGroup size="md" disabled={true}>
        <Button outline color="primary">Button</Button>
        <Button size="md">Button</Button>
      </ButtonGroup>
      <Button color="emerald" pill={false} shadow>Button</Button>
      <GradientButton color="cyanToBlue" tag="span" disabled={true}>
        <p>Gradient Button</p>
      </GradientButton>
    </div>
    <h1>card</h1>
    <Card
      href="/cards"
      color="orange"
      shadow="lg"
      size="md"
      class="p-4 sm:p-6 md:p-8"
    >
      <h5
        class="mb-2 text-2xl font-bold tracking-tight text-gray-900 dark:text-white"
      >
        Noteworthy technology acquisitions 2021
      </h5>
      <p class="leading-tight font-normal text-gray-700 dark:text-gray-400">
        Here are the biggest enterprise technology acquisitions of 2021 so far,
        in reverse chronological order.
      </p>
    </Card>
    <div class="max-w-4xl space-y-4">
      <Carousel {images} bind:index>
        <Controls />
        <CarouselIndicators />
      </Carousel>
      <Thumbnails {images} bind:index />
    </div>
    <h1>clipboard</h1>
    <div class="flex gap-x-1">
      <input bind:value class="w-64" />
      <Clipboard bind:value bind:success class="w-24">
        {#if success}
          <svg
            xmlns="http://www.w3.org/2000/svg"
            fill="none"
            color="currentColor"
            class="h-5 w-5 shrink-0"
            viewBox="0 0 24 24"
            aria-hidden="true"
            ><!----><!----><path
              stroke="currentColor"
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M5 11.917 9.724 16.5 19 7.5"
              stroke-width="2"
            ></path></svg
          >
        {:else}
          <svg
            xmlns="http://www.w3.org/2000/svg"
            fill="currentColor"
            class="h-5 w-5 shrink-0"
            viewBox="0 0 24 24"
            aria-hidden="true"
            ><!----><!----><path
              fill-rule="evenodd"
              d="M8 3a1 1 0 0 1 1-1h6a1 1 0 0 1 1 1h2a2 2 0 0 1 2 2v15a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h2Zm6 1h-4v2H9a1 1 0 0 0 0 2h6a1 1 0 1 0 0-2h-1V4Z"
              clip-rule="evenodd"
            ></path></svg
          >
        {/if}
      </Clipboard>
    </div>
    <h1>dark mode</h1>
    <div class="flex gap-x-1">
      <DarkMode
        class="border text-primary-500 dark:border-gray-800 dark:text-primary-600 cursor-pointer"
      />
    </div>

    <h1>datepicker</h1>
    <div class="mb-64 md:w-1/2">
      <Datepicker bind:value={selectedDate} />
      <p class="mt-4">
        Selected date: {selectedDate
          ? selectedDate.toLocaleDateString()
          : "None"}
      </p>
    </div>
    <div class="md:w-1/2">
      <Datepicker color="cyan" inline bind:value={selectedDate} />
      <p class="mt-4">
        Selected date: {selectedDate
          ? selectedDate.toLocaleDateString()
          : "None"}
      </p>
    </div>
    <div class="mb-64 md:w-1/2">
      <Datepicker
        dateFormat={{ year: "numeric", month: "short", day: "2-digit" }}
      />
    </div>
    <div class="mb-64 md:w-1/2">
      <Datepicker
        color="lime"
        range
        bind:rangeFrom={dateRange.from}
        bind:rangeTo={dateRange.to}
      />
      <p class="mt-4">
        Selected range:
        {dateRange.from ? dateRange.from.toLocaleDateString() : "None"} -
        {dateRange.to ? dateRange.to.toLocaleDateString() : "None"}
      </p>

      <h1>modal</h1>

      <Button onclick={() => (popupModal = true)}>Pop-up modal</Button>

      <Modal
        form
        bind:open={popupModal}
        size="xs"
        transition={slide}
        title="Delete Product"
      >
        <div class="text-center">
          <h3 class="mb-5 text-lg font-normal text-gray-500 dark:text-gray-400">
            Are you sure you want to delete this product?
          </h3>
          <div class="space-x-2">
            <Button type="submit" value="yes" color="red">Yes, I'm sure</Button>
            <Button type="submit" value="no" color="alternative"
              >No, cancel</Button
            >
          </div>
        </div>
      </Modal>
      <h1>footer</h1>
      <Footer>
        <FooterCopyright
          href="/"
          by="Flowbite™"
          year={new Date().getFullYear()}
        />
        <FooterLinkGroup
          class="mt-3 flex flex-wrap items-center text-sm text-gray-500 sm:mt-0 dark:text-gray-400"
        >
          <FooterLink href="/">About</FooterLink>
          <FooterLink href="/">Privacy Policy</FooterLink>
          <FooterLink href="/">Licensing</FooterLink>
          <FooterLink href="/">Contact</FooterLink>
        </FooterLinkGroup>
      </Footer>
      <h1>kanban</h1>
      <KanbanBoard bind:columns></KanbanBoard>
      <h1>kbd</h1>
      <div class="flex">
        <Kbd>Ctrl</Kbd>+<Kbd>C</Kbd>
        <span class="ml-2 text-gray-500">to copy</span>
      </div>
      <div class="flex">
        <Kbd>Ctrl</Kbd>+<Kbd>V</Kbd>
        <span class="ml-2 text-gray-500">to paste</span>
      </div>
      <h1>list-group</h1>
      <div class="flex">
        <Listgroup
          active
          items={buttons}
          horizontal
          border={false}
          rounded={false}
          onclick={(e) => alert(Object.entries(e?.detail ?? {}))}
        ></Listgroup>
      </div>
    </div>
  </ThemeProvider>
</div>
