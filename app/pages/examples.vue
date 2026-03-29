<template>
    <div class="min-h-screen">
        <UContainer>
            {{ $t('home') }}
            <div>
                <SharedDrawer label="drawer">
                    <div class="w-[300px]">
                        Lorem ipsum dolor sit amet consectetur adipisicing elit. Placeat dolor ex nisi quod accusantium
                        at
                        inventore,
                        beatae quae sed numquam ipsa necessitatibus adipisci ut laudantium ad repudiandae nulla saepe
                        laborum.
                    </div>
                </SharedDrawer>
            </div>

            <!-- ── Shared Dialog ─────────────────────────── -->
            <div>
                <SharedDialog label="Dialog" title="Shared Dialog" description="This is a reusable dialog component.">
                    111111
                </SharedDialog>
            </div>

        </UContainer>
        <!-- ── Shared Drawer ─────────────────────────── -->


    </div>
</template>
