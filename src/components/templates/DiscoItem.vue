<template>
  <div class="col-sm-6 col-md-3 disk">
    <slot name="imgCover"></slot>
    <h3>
      <slot name="title"></slot>
    </h3>
    <small>
      <slot name="formatYear"></slot><br>
      <slot name="label"></slot>
    </small>
  </div>
</template>
