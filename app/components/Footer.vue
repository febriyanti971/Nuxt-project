<template>
    <section class="footer">
        <div class="container">
            <div class="row g-10">
                <div class="col-2">
                     <ul class="list-unstyled">
                        <li class="py-3"><h5>About us</h5></li>
                        <li>Organisation</li>
                        <li>Partners</li>
                     </ul>
                </div>
                <div class="col-2">
                     <ul class="list-unstyled">
                        <li class="py-3"><h5>Interesting Links</h5></li>
                        <li>Photo Gallery</li>
                        <li>Our Team</li>
                     </ul>
                </div>
                <div class="col-2">
                     <ul class="list-unstyled">
                        <li class="py-3"><h5>Achievements</h5></li>
                        <li>Winning Awards</li>
                        <li>Press</li>
                     </ul>
                </div>
                <div class="col-4">
                     <h4 class="py-3">Press</h4>
                     <p>Bendum dolor eu varius. Morbi fermentum velitsodales 
                        egetonec. volutpat orci. Sed ipsum felis, tristique                     
                        egestas et, convallis ac velitn consequat nec luctus.</p>
                </div>
                            </div>
                <div class="last-footer d-flex justify-content-center">
                     <ul class="list-unstyled">
                        <li class="contact-item"><img src="/asset-icon/icon-telepon.svg" class="py-1">Phone: (+63) 236 6322 </li>
                        <li class="contact-item"><img src="/asset-icon/icon-gmail.svg" class="py-1">public@news.com</li>
                        <li class="contact-item"><img src="/asset-icon/icon-jam.svg" class="py-2"><span>Mon - Fri: 10am - 6pm<br>
                                                                                                     Sat - Sun: 10am - 6pm</span></li>
                        <li class="contact-item"><img src="/asset-icon/icon-lokasi.svg">639 Jade Valley, Washington Dc</li>
                     </ul>
                </div>
        </div>
    </section>
</template>

<style>
.footer {
    background-color: #07263B;
    color: #fff;
    padding: 100px 80px;
}

.footer .row{
    gap: 60px;
}

li {
    padding: 5px 0;
}

.last-footer ul{
    display: flex;
    gap: 80px;         
    align-items: flex-start;
    padding-top: 83px;
}

.contact-item{
    display: grid;
    grid-template-columns: 24px 1fr;
    gap: 10px;
    align-items: start;
}
</style>
