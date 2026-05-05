<template>
  <div class="min-h-screen bg-gray-100">
    <!-- Mobile Sidebar Toggle -->
    <div class="lg:hidden fixed top-0 left-0 right-0 bg-blue-800 text-white p-2 sm:p-4 flex justify-between items-center z-50">
      <h1 class="text-lg sm:text-xl font-bold truncate mr-2">Reception Panel</h1>
      <button @click="mobileSidebarOpen = !mobileSidebarOpen" class="text-white focus:outline-none flex-shrink-0">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
        </svg>
      </button>
    </div>

    <!-- Sidebar -->
    <div 
      class="fixed inset-y-0 left-0 w-64 bg-blue-800 text-white transform lg:translate-x-0 transition-transform duration-300 ease-in-out z-40"
      :class="{'translate-x-0': mobileSidebarOpen, '-translate-x-full': !mobileSidebarOpen}"
    >
      <div class="p-4 border-b border-blue-700">
        <h1 class="text-xl font-bold">Reception Panel</h1>
        <div class="text-sm mt-1 truncate">{{ currentUser?.email }}</div>
      </div>
      <nav class="p-4 space-y-2">
        <button 
          @click="activeTab = 'monitoring'; mobileSidebarOpen = false" 
          :class="['w-full text-left px-4 py-2 rounded transition flex items-center', activeTab === 'monitoring' ? 'bg-blue-700' : 'hover:bg-blue-700']"
        >
          <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"/>
          </svg>
          Monitoring Board
        </button>
        <button 
          @click="activeTab = 'checkins'; mobileSidebarOpen = false" 
          :class="['w-full text-left px-4 py-2 rounded transition flex items-center', activeTab === 'checkins' ? 'bg-blue-700' : 'hover:bg-blue-700']"
        >
          <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2"/>
          </svg>
          Guest Check-Ins
        </button>
        <button 
          @click="activeTab = 'visitors'; mobileSidebarOpen = false" 
          :class="['w-full text-left px-4 py-2 rounded transition flex items-center', activeTab === 'visitors' ? 'bg-blue-700' : 'hover:bg-blue-700']"
        >
          <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"/>
          </svg>
          Visitor Access
        </button>
        
        <div class="pt-4 mt-4 border-t border-blue-700"></div>
        
        <button 
          @click="logout" 
          class="px-4 py-2 rounded hover:bg-blue-700 transition flex items-center w-full"
        >
          <svg class="w-5 h-5 mr-2 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"/>
          </svg>
          Logout
        </button>
      </nav>
    </div>

    <!-- Overlay -->
    <div 
      v-if="mobileSidebarOpen"
      @click="mobileSidebarOpen = false"
      class="fixed inset-0 bg-black bg-opacity-50 z-30 lg:hidden"
    ></div>

    <!-- Main Content -->
    <div class="lg:ml-64 pt-16 lg:pt-0 p-2 sm:p-4 md:p-8">
      <div class="flex flex-col space-y-3 sm:space-y-4 lg:flex-row lg:justify-between lg:items-start mb-4 sm:mb-6 md:mb-8 lg:space-y-0 gap-2 lg:gap-4">
        <!-- Title and Hotel Section -->
        <div class="flex flex-col space-y-2 min-w-0 flex-1">
          <h2 class="text-xl sm:text-2xl font-bold flex-shrink-0">
            {{ activeTab === 'monitoring' ? 'Live Monitoring Board' : (activeTab === 'checkins' ? 'Guest Check-Ins' : 'Visitor Access Control') }}
          </h2>
          
          <!-- Hotel Selection/Display -->
          <div class="flex flex-col xs:flex-row xs:items-center gap-2 min-w-0">
            <span class="text-sm font-medium text-gray-600 flex-shrink-0 xs:text-base">Hotel:</span>
            <div v-if="assignedHotels.length > 1" class="relative min-w-0 flex-1 max-w-md">
              <select v-model="currentHotelId" class="border rounded px-3 py-2 text-sm w-full bg-white shadow-sm focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                <option v-for="hotel in assignedHotels" :value="hotel.id" :key="hotel.id">{{ hotel.name }}</option>
              </select>
            </div>
            <span v-else-if="assignedHotels.length === 1" class="text-sm font-semibold text-blue-600 bg-blue-50 px-3 py-2 rounded border flex-1 xs:flex-initial min-w-0">
              {{ assignedHotels[0].name }}
            </span>
          </div>
        </div>
        
        <!-- Actions -->
        <div class="flex gap-2">
          <button 
            @click="showManualCheckinModal = true"
            class="bg-green-600 hover:bg-green-700 text-white px-3 sm:px-4 py-2 rounded flex items-center justify-center text-sm sm:text-base transition-colors shadow-sm"
          >
            <svg class="w-4 h-4 sm:w-5 sm:h-5 mr-1 sm:mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6m0 0v6m0-6h6m-6 0H6"/>
            </svg>
            <span>Manual Check-In</span>
          </button>

          <button 
            v-if="activeTab === 'visitors'"
            @click="showVisitorModal = true"
            class="bg-blue-600 hover:bg-blue-700 text-white px-3 sm:px-4 py-2 rounded flex items-center justify-center text-sm sm:text-base transition-colors shadow-sm"
          >
            <svg class="w-4 h-4 sm:w-5 sm:h-5 mr-1 sm:mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6m0 0v6m0-6h6m-6 0H6"/>
            </svg>
            <span>New Visitor</span>
          </button>
          
          <button 
            @click="downloadReport" 
            class="bg-gray-200 hover:bg-gray-300 px-3 sm:px-4 py-2 rounded flex items-center justify-center text-sm sm:text-base flex-shrink-0 transition-colors"
            :disabled="(activeTab === 'checkins' ? filteredAndSortedGuests : filteredAndSortedVisitors).length === 0"
          >
            <svg class="w-4 h-4 sm:w-5 sm:h-5 mr-1 sm:mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/>
            </svg>
            <span class="hidden sm:inline">Download Report</span>
            <span class="sm:hidden">Report</span>
          </button>
        </div>
      </div>

      <!-- Property Summary (Real-time monitoring) -->
      <div v-if="assignedHotels.length > 0" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4 mb-6">
        <div class="bg-white p-4 rounded-xl shadow-sm border-l-4 border-green-500">
          <div class="text-xs text-gray-500 font-bold uppercase tracking-wider">Available Rooms</div>
          <div class="text-2xl font-bold text-gray-800">{{ roomCounts.available }}</div>
        </div>
        <div class="bg-white p-4 rounded-xl shadow-sm border-l-4 border-red-500">
          <div class="text-xs text-gray-500 font-bold uppercase tracking-wider">Occupied</div>
          <div class="text-2xl font-bold text-gray-800">{{ roomCounts.occupied }}</div>
        </div>
        <div class="bg-white p-4 rounded-xl shadow-sm border-l-4 border-yellow-500">
          <div class="text-xs text-gray-500 font-bold uppercase tracking-wider">Cleaning</div>
          <div class="text-2xl font-bold text-gray-800">{{ roomCounts.cleaning }}</div>
        </div>
        <div class="bg-white p-4 rounded-xl shadow-sm border-l-4 border-blue-500">
          <div class="text-xs text-gray-500 font-bold uppercase tracking-wider">Today's Arrivals</div>
          <div class="text-2xl font-bold text-gray-800">{{ arrivalsTodayCount }}</div>
        </div>
      </div>

      <!-- Monitoring Grid View -->
      <div v-if="activeTab === 'monitoring'" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4 mb-8">
        <div v-for="room in rooms" :key="room.id" 
          class="bg-white rounded-xl shadow-sm overflow-hidden border-t-4 transition-all hover:shadow-md"
          :class="{
            'border-green-500': room.status === 'available',
            'border-red-500': room.status === 'occupied',
            'border-yellow-500': room.status === 'cleaning',
            'border-gray-500': room.status === 'out_of_service'
          }"
        >
          <div class="p-4">
            <div class="flex justify-between items-start mb-2">
              <div>
                <h3 class="text-lg font-bold text-gray-900">{{ room.name }}</h3>
                <p class="text-xs text-gray-500 capitalize">{{ room.type }} • cap: {{ room.capacity }}</p>
              </div>
              <span class="px-2 py-0.5 rounded text-[10px] font-bold uppercase"
                :class="{
                  'bg-green-100 text-green-800': room.status === 'available',
                  'bg-red-100 text-red-800': room.status === 'occupied',
                  'bg-yellow-100 text-yellow-800': room.status === 'cleaning',
                  'bg-gray-100 text-gray-800': room.status === 'out_of_service'
                }"
              >
                {{ room.status.replace('_', ' ') }}
              </span>
            </div>

            <div v-if="room.status === 'occupied'" class="mt-4 p-3 bg-red-50 rounded-lg">
              <p class="text-[10px] text-red-600 font-bold uppercase mb-1">Current Guest</p>
              <p class="text-sm font-semibold text-gray-800">{{ room.currentGuestName || 'Unknown' }}</p>
              <div class="flex flex-wrap gap-2 mt-2">
                <button @click="quickCheckOut(room)" class="text-[10px] font-bold text-red-700 hover:underline uppercase">Check-out</button>
                <button @click="openExtendModal(room)" class="text-[10px] font-bold text-blue-700 hover:underline uppercase">Extend</button>
                <button @click="openReceiptModal(room)" class="text-[10px] font-bold text-green-700 hover:underline uppercase">Receipt</button>
                <button @click="openChangeRoomModal(room)" class="text-[10px] font-bold text-orange-700 hover:underline uppercase">Change Room</button>
              </div>
            </div>
            
            <div v-else-if="room.status === 'cleaning'" class="mt-4 p-3 bg-yellow-50 rounded-lg text-center">
              <p class="text-xs text-yellow-800 font-medium mb-2">Room is being cleaned</p>
              <button @click="updateRoomStatusLocal(room.id, 'available')" class="bg-yellow-600 text-white px-3 py-1 rounded text-xs font-bold w-full uppercase">Mark Ready</button>
            </div>

            <div v-else class="mt-4 h-20 flex items-center justify-center border-2 border-dashed border-gray-100 rounded-lg">
              <p class="text-xs text-gray-400">No active stay</p>
            </div>
            
            <div class="mt-4 flex flex-wrap gap-2 pt-4 border-t border-gray-50">
              <button @click="updateRoomStatusLocal(room.id, 'cleaning')" class="text-[10px] bg-gray-100 hover:bg-gray-200 px-2 py-1 rounded font-bold text-gray-600 uppercase">Cleaning</button>
              <button @click="updateRoomStatusLocal(room.id, 'out_of_service')" class="text-[10px] bg-gray-100 hover:bg-gray-200 px-2 py-1 rounded font-bold text-gray-600 uppercase">OOS</button>
            </div>
          </div>
        </div>
      </div>

      <!-- Filters -->
      <div v-if="activeTab !== 'monitoring'" class="bg-white p-3 sm:p-4 rounded-lg shadow mb-4 sm:mb-6">
        <div v-if="activeTab === 'checkins'" class="flex flex-wrap gap-2 sm:gap-4 items-end">
          <div class="w-full sm:w-auto min-w-0">
            <label class="block text-xs sm:text-sm font-medium text-gray-700 mb-1">Status</label>
            <select v-model="statusFilter" class="border rounded px-2 sm:px-3 py-1 sm:py-2 w-full sm:w-32 md:w-40 text-sm">
              <option value="all">All</option>
              <option value="pending">Pending</option>
              <option value="checked-in">Checked-In</option>
            </select>
          </div>
          <div class="w-full sm:w-auto min-w-0 flex-1 sm:flex-initial">
            <label class="block text-xs sm:text-sm font-medium text-gray-700 mb-1">Search by Name</label>
            <input type="text" v-model="searchQuery" placeholder="Search guest name..." class="border rounded px-2 sm:px-3 py-1 sm:py-2 w-full sm:w-48 md:w-64 text-sm">
          </div>
          <div class="w-full sm:w-auto">
            <button @click="clearFilters" class="bg-gray-200 hover:bg-gray-300 px-3 sm:px-4 py-1 sm:py-2 rounded w-full text-sm">Clear Filters</button>
          </div>
        </div>
        
        <div v-else class="flex flex-wrap gap-2 sm:gap-4 items-end">
          <div class="w-full sm:w-auto min-w-0">
            <label class="block text-xs sm:text-sm font-medium text-gray-700 mb-1">Visitor Status</label>
            <select v-model="visitorStatusFilter" class="border rounded px-2 sm:px-3 py-1 sm:py-2 w-full sm:w-32 md:w-40 text-sm">
              <option value="all">All</option>
              <option value="pending">Upcoming</option>
              <option value="arrived">Arrived</option>
              <option value="left">Left</option>
            </select>
          </div>
          <div class="w-full sm:w-auto min-w-0 flex-1 sm:flex-initial">
            <label class="block text-xs sm:text-sm font-medium text-gray-700 mb-1">Search Visitor</label>
            <input type="text" v-model="visitorSearchQuery" placeholder="Name or Email..." class="border rounded px-2 sm:px-3 py-1 sm:py-2 w-full sm:w-48 md:w-64 text-sm">
          </div>
          <div class="w-full sm:w-auto">
            <button @click="clearFilters" class="bg-gray-200 hover:bg-gray-300 px-3 sm:px-4 py-1 sm:py-2 rounded w-full text-sm">Clear Filters</button>
          </div>
        </div>
      </div>

      <!-- Loading State -->
      <div v-if="loading" class="flex justify-center p-8">
        <svg class="animate-spin h-8 w-8 text-blue-600" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
          <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
          <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
        </svg>
      </div>

      <!-- Data Tables -->
      <div v-else class="bg-white rounded-lg shadow overflow-hidden">
        <div class="overflow-x-auto">
          <!-- Guest Table -->
          <table v-if="activeTab === 'checkins'" class="min-w-full divide-y divide-gray-200">
            <thead class="bg-gray-50">
              <tr>
                <th class="px-2 sm:px-4 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Name / ID</th>
                <th class="px-2 sm:px-4 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Room / Stay</th>
                <th class="px-2 sm:px-4 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Check-In / Out</th>
                <th class="px-2 sm:px-4 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Docs</th>
                <th class="px-2 sm:px-4 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Status</th>
                <th class="px-2 sm:px-4 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Actions</th>
              </tr>
            </thead>
            <tbody class="bg-white divide-y divide-gray-200">
              <tr v-for="guest in paginatedItems" :key="guest.id">
                <td class="px-2 sm:px-4 py-4 whitespace-nowrap">
                  <div class="font-medium text-gray-900 text-sm">{{ guest.guestName }}</div>
                  <div class="text-xs text-gray-500">{{ guest.nationality }}</div>
                </td>
                <td class="px-2 sm:px-4 py-4 whitespace-nowrap">
                  <div class="text-sm font-semibold text-blue-700">{{ guest.roomName || 'N/A' }}</div>
                  <div class="text-xs text-gray-500 capitalize">{{ guest.stayType || 'Daily' }}</div>
                </td>
                <td class="px-2 sm:px-4 py-4 whitespace-nowrap text-xs text-gray-500">
                  <div class="font-medium">In: {{ formatDateReception(guest.checkInDate) }}</div>
                  <div>Out: {{ formatDateReception(guest.checkOutDate) }}</div>
                  <div class="text-[10px] text-gray-400 mt-1">{{ guest.source }} | {{ guest.amount }} RWF</div>
                </td>
                <td class="px-2 sm:px-4 py-4 whitespace-nowrap text-xs text-gray-500">
                  <div class="flex flex-col gap-1">
                    <button @click="viewDocument(guest.passportURL, 'passport')" class="text-blue-600 hover:underline text-left" :disabled="!guest.passportURL">ID/Passport</button>
                    <button @click="viewDocument(guest.reservationURL, 'reservation')" class="text-blue-600 hover:underline text-left" :disabled="!guest.reservationURL">Reservation</button>
                  </div>
                </td>
                <td class="px-2 sm:px-4 py-4 whitespace-nowrap">
                  <span class="px-2 inline-flex text-xs leading-5 font-semibold rounded-full" :class="statusClass(guest.status)">{{ guest.status }}</span>
                </td>
                <td class="px-2 sm:px-4 py-4 whitespace-nowrap text-xs sm:text-sm font-medium">
                  <div class="flex flex-col gap-1">
                    <button v-if="guest.status === 'pending'" @click="markAsCheckedIn(guest.id)" class="bg-green-600 hover:bg-green-700 text-white px-2 py-1 rounded text-xs">Check In</button>
                    <button v-if="guest.status === 'checked-in'" @click="markAsCheckedOut(guest)" class="bg-blue-600 hover:bg-blue-700 text-white px-2 py-1 rounded text-xs">Check Out</button>
                    <button v-if="guest.status === 'checked-in'" @click="openChangeRoomModalFromGuest(guest)" class="bg-orange-500 hover:bg-orange-600 text-white px-2 py-1 rounded text-xs mt-1">Change Room</button>
                    <button @click="deleteCheckin(guest.id)" class="text-red-600 hover:text-red-800">Delete</button>
                  </div>
                </td>
              </tr>
            </tbody>
          </table>

          <!-- Visitor Table -->
          <table v-else class="min-w-full divide-y divide-gray-200">
            <thead class="bg-gray-50">
              <tr>
                <th class="px-2 sm:px-4 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Visitor</th>
                <th class="px-2 sm:px-4 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Visiting</th>
                <th class="px-2 sm:px-4 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Schedule</th>
                <th class="px-2 sm:px-4 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Type</th>
                <th class="px-2 sm:px-4 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Status</th>
                <th class="px-2 sm:px-4 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Actions</th>
              </tr>
            </thead>
            <tbody class="bg-white divide-y divide-gray-200">
              <tr v-for="visitor in paginatedItems" :key="visitor.id">
                <td class="px-2 sm:px-4 py-4">
                  <div class="text-sm font-medium text-gray-900">{{ visitor.fullName }}</div>
                  <div class="text-xs text-gray-500">{{ visitor.phone }}</div>
                </td>
                <td class="px-2 sm:px-4 py-4">
                  <div class="text-sm text-gray-900">{{ visitor.visitingPerson }}</div>
                  <div class="text-xs text-gray-500">Unit: {{ visitor.apartmentRoom }}</div>
                </td>
                <td class="px-2 sm:px-4 py-4">
                  <div class="text-xs text-gray-900">{{ formatDateReception(visitor.visitDateTime) }} {{ formatTime(visitor.visitDateTime) }}</div>
                  <div class="text-xs text-red-500">Expires: {{ formatTime(visitor.expiryDateTime) }}</div>
                </td>
                <td class="px-2 sm:px-4 py-4 text-xs">
                  <span class="px-2 py-1 bg-blue-50 text-blue-700 rounded-md capitalize font-medium">{{ visitor.visitorType }}</span>
                </td>
                <td class="px-2 sm:px-4 py-4">
                  <span class="px-2 inline-flex text-xs leading-5 font-semibold rounded-full" 
                    :class="{
                      'bg-yellow-100 text-yellow-800': visitor.status === 'pending',
                      'bg-green-100 text-green-800': visitor.status === 'arrived',
                      'bg-gray-100 text-gray-800': visitor.status === 'left'
                    }">
                    {{ visitor.status }}
                  </span>
                </td>
                <td class="px-2 sm:px-4 py-4 text-xs font-medium">
                  <div class="flex flex-wrap gap-2">
                    <button v-if="visitor.status === 'pending'" @click="markVisitorStatus(visitor.id, 'arrived')" class="bg-green-600 hover:bg-green-700 text-white px-2 py-1 rounded">Mark Arrived</button>
                    <button v-if="visitor.status === 'arrived'" @click="markVisitorStatus(visitor.id, 'left')" class="bg-blue-600 hover:bg-blue-700 text-white px-2 py-1 rounded">Mark Left</button>
                    <button @click="showQRCode(visitor)" class="text-blue-600 hover:text-blue-900">QR Code</button>
                    <button @click="deleteVisitor(visitor.id)" class="text-red-600 hover:text-red-900">Delete</button>
                  </div>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Pagination Controls -->
        <div class="bg-white px-2 sm:px-4 md:px-6 py-3 flex flex-col sm:flex-row items-center justify-between border-t border-gray-200 gap-3 sm:gap-0">
          <div class="text-xs sm:text-sm text-gray-700 order-2 sm:order-1">
            Showing <span class="font-medium">{{ (currentPage - 1) * pageSize + 1 }}</span> to 
            <span class="font-medium">{{ Math.min(currentPage * pageSize, activeTab === 'checkins' ? filteredAndSortedGuests.length : filteredAndSortedVisitors.length) }}</span> of 
            <span class="font-medium">{{ activeTab === 'checkins' ? filteredAndSortedGuests.length : filteredAndSortedVisitors.length }}</span> results
          </div>
          <div class="flex items-center space-x-2 order-1 sm:order-2">
            <span class="text-xs sm:text-sm text-gray-700">Rows:</span>
            <select 
              v-model="pageSize" 
              class="border rounded px-1 sm:px-2 py-1 text-xs sm:text-sm"
              @change="currentPage = 1"
            >
              <option value="10">10</option>
              <option value="25">25</option>
              <option value="50">50</option>
              <option value="100">100</option>
            </select>
          </div>
          <div class="order-3">
            <nav class="relative z-0 inline-flex rounded-md shadow-sm -space-x-px" aria-label="Pagination">
              <button 
                @click="currentPage--" 
                :disabled="currentPage === 1"
                class="relative inline-flex items-center px-1 sm:px-2 py-1 sm:py-2 rounded-l-md border border-gray-300 bg-white text-xs sm:text-sm font-medium text-gray-500 hover:bg-gray-50 disabled:opacity-50 disabled:cursor-not-allowed"
              >
                <span class="sr-only">Previous</span>
                <svg class="h-4 w-4 sm:h-5 sm:w-5" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true">
                  <path fill-rule="evenodd" d="M12.707 5.293a1 1 0 010 1.414L9.414 10l3.293 3.293a1 1 0 01-1.414 1.414l-4-4a1 1 0 010-1.414l4-4a1 1 0 011.414 0z" clip-rule="evenodd" />
                </svg>
              </button>
              <button 
                v-for="page in visiblePages" 
                :key="page"
                @click="currentPage = page"
                :class="[
                  'relative inline-flex items-center px-2 sm:px-4 py-1 sm:py-2 border text-xs sm:text-sm font-medium',
                  currentPage === page 
                    ? 'z-10 bg-blue-50 border-blue-500 text-blue-600' 
                    : 'bg-white border-gray-300 text-gray-500 hover:bg-gray-50'
                ]"
              >
                {{ page }}
              </button>
              <button 
                @click="currentPage++" 
                :disabled="currentPage === totalPages"
                class="relative inline-flex items-center px-1 sm:px-2 py-1 sm:py-2 rounded-r-md border border-gray-300 bg-white text-xs sm:text-sm font-medium text-gray-500 hover:bg-gray-50 disabled:opacity-50 disabled:cursor-not-allowed"
              >
                <span class="sr-only">Next</span>
                <svg class="h-4 w-4 sm:h-5 sm:w-5" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true">
                  <path fill-rule="evenodd" d="M7.293 14.707a1 1 0 010-1.414L10.586 10 7.293 6.707a1 1 0 011.414-1.414l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414 0z" clip-rule="evenodd" />
                </svg>
              </button>
            </nav>
          </div>
        </div>
      </div>

      <!-- Empty State -->
      <div v-if="!loading && !visitorLoading && (activeTab === 'checkins' ? filteredAndSortedGuests : filteredAndSortedVisitors).length === 0" class="bg-white shadow rounded-lg p-8 text-center mt-6">
        <p class="text-gray-500 text-sm sm:text-base">
          {{ assignedHotels.length === 0 ? 'No hotel assigned to your account' : 'No records found matching your filters' }}
        </p>
      </div>

      <!-- Visitor Creation Modal -->
      <div v-if="showVisitorModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-2 sm:p-4 z-50">
        <div class="bg-white rounded-xl shadow-2xl max-w-2xl w-full max-h-[95vh] overflow-hidden flex flex-col">
          <div class="p-4 sm:p-6 border-b flex justify-between items-center bg-blue-50">
            <h3 class="text-lg sm:text-xl font-bold text-blue-900">Create Visitor Access</h3>
            <button @click="showVisitorModal = false" class="text-gray-500 hover:text-gray-700">
              <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
          </div>
          
          <div class="flex-1 overflow-y-auto p-4 sm:p-6 space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-sm font-semibold text-gray-700 mb-1">Visitor Full Name *</label>
                <input v-model="newVisitor.fullName" type="text" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-blue-500 outline-none" placeholder="e.g. John Doe">
              </div>
              <div>
                <label class="block text-sm font-semibold text-gray-700 mb-1">Visitor Type</label>
                <select v-model="newVisitor.visitorType" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-blue-500 outline-none">
                  <option value="guest">Guest Visitor</option>
                  <option value="business">Business Visitor</option>
                  <option value="family">Family</option>
                  <option value="supplier">Supplier</option>
                </select>
              </div>
              <div>
                <label class="block text-sm font-semibold text-gray-700 mb-1">Email Address *</label>
                <input v-model="newVisitor.email" type="email" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-blue-500 outline-none" placeholder="john@example.com">
              </div>
              <div>
                <label class="block text-sm font-semibold text-gray-700 mb-1">Phone Number *</label>
                <input v-model="newVisitor.phone" type="tel" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-blue-500 outline-none" placeholder="+250 ...">
              </div>
              <div>
                <label class="block text-sm font-semibold text-gray-700 mb-1">Visiting Apartment/Room</label>
                <input v-model="newVisitor.apartmentRoom" type="text" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-blue-500 outline-none" placeholder="e.g. Suite 402">
              </div>
              <div>
                <label class="block text-sm font-semibold text-gray-700 mb-1">Visiting Person</label>
                <input v-model="newVisitor.visitingPerson" type="text" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-blue-500 outline-none" placeholder="Name of resident/guest">
              </div>
              <div>
                <label class="block text-sm font-semibold text-gray-700 mb-1">Visit Date & Time *</label>
                <input v-model="newVisitor.visitDateTime" type="datetime-local" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-blue-500 outline-none">
              </div>
              <div>
                <label class="block text-sm font-semibold text-gray-700 mb-1">Access Expiry Time *</label>
                <input v-model="newVisitor.expiryDateTime" type="datetime-local" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-blue-500 outline-none">
              </div>
            </div>
            <div>
              <label class="block text-sm font-semibold text-gray-700 mb-1">ID/Passport Number (Optional)</label>
              <input v-model="newVisitor.idNumber" type="text" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-blue-500 outline-none" placeholder="Document ID">
            </div>
            <div>
              <label class="block text-sm font-semibold text-gray-700 mb-1">Notes</label>
              <textarea v-model="newVisitor.notes" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-blue-500 outline-none h-20" placeholder="Additional details..."></textarea>
            </div>
          </div>
          
          <div class="p-4 sm:p-6 border-t flex flex-col sm:flex-row gap-3">
            <button @click="showVisitorModal = false" class="flex-1 bg-gray-100 hover:bg-gray-200 text-gray-800 font-bold py-2 rounded-lg transition">Cancel</button>
            <button @click="createVisitorAccess" :disabled="visitorLoading" class="flex-1 bg-blue-600 hover:bg-blue-700 text-white font-bold py-2 rounded-lg transition disabled:opacity-50">
              {{ visitorLoading ? 'Creating...' : 'Generate Visitor Access' }}
            </button>
          </div>
        </div>
      </div>

      <!-- Manual Check-In Modal -->
      <div v-if="showManualCheckinModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-2 sm:p-4 z-50">
        <div class="bg-white rounded-xl shadow-2xl max-w-4xl w-full max-h-[95vh] overflow-hidden flex flex-col">
          <div class="p-4 sm:p-6 border-b flex justify-between items-center bg-green-50">
            <h3 class="text-lg sm:text-xl font-bold text-green-900">Manual Guest Check-In</h3>
            <button @click="showManualCheckinModal = false" class="text-gray-500 hover:text-gray-700">
              <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
          </div>
          
          <div class="flex-1 overflow-y-auto p-4 sm:p-6 space-y-6">
            <!-- Guest Information -->
            <section>
              <h4 class="text-md font-bold text-gray-800 mb-4 pb-2 border-b">Guest Information</h4>
              <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4">
                <div>
                  <label class="block text-sm font-semibold text-gray-700 mb-1">Guest Full Name *</label>
                  <input v-model="manualCheckinForm.guestName" type="text" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-green-500 outline-none" placeholder="e.g. John Doe">
                </div>
                <div>
                  <label class="block text-sm font-semibold text-gray-700 mb-1">Phone Number *</label>
                  <input v-model="manualCheckinForm.phone" type="tel" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-green-500 outline-none" placeholder="+250 ...">
                </div>
                <div>
                  <label class="block text-sm font-semibold text-gray-700 mb-1">Email Address</label>
                  <input v-model="manualCheckinForm.email" type="email" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-green-500 outline-none" placeholder="john@example.com">
                </div>
                <div>
                  <label class="block text-sm font-semibold text-gray-700 mb-1">ID/Passport Number *</label>
                  <input v-model="manualCheckinForm.idNumber" type="text" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-green-500 outline-none" placeholder="Document ID">
                </div>
                <div>
                  <label class="block text-sm font-semibold text-gray-700 mb-1">Nationality</label>
                  <input v-model="manualCheckinForm.nationality" type="text" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-green-500 outline-none" placeholder="e.g. Rwandan">
                </div>
              </div>
            </section>

            <!-- Stay Details -->
            <section>
              <h4 class="text-md font-bold text-gray-800 mb-4 pb-2 border-b">Stay Details</h4>
              <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4">
                <div>
                  <label class="block text-sm font-semibold text-gray-700 mb-1">Select Room *</label>
                  <select v-model="manualCheckinForm.roomId" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-green-500 outline-none">
                    <option value="" disabled>Select a room</option>
                    <option v-for="room in rooms.filter(r => r.status === 'available')" :key="room.id" :value="room.id">
                      {{ room.name }} ({{ room.type }})
                    </option>
                  </select>
                </div>
                <div>
                  <label class="block text-sm font-semibold text-gray-700 mb-1">Stay Type</label>
                  <select v-model="manualCheckinForm.stayType" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-green-500 outline-none">
                    <option value="daily">Daily Stay</option>
                    <option value="hourly">Hourly Stay</option>
                    <option value="monthly">Monthly Stay</option>
                  </select>
                </div>
                <div>
                  <label class="block text-sm font-semibold text-gray-700 mb-1">Check-In Date/Time *</label>
                  <input v-model="manualCheckinForm.checkInDate" type="datetime-local" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-green-500 outline-none">
                </div>
                <div>
                  <label class="block text-sm font-semibold text-gray-700 mb-1">Check-Out Date/Time *</label>
                  <input v-model="manualCheckinForm.checkOutDate" type="datetime-local" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-green-500 outline-none">
                </div>
              </div>
            </section>

            <!-- Payment Details -->
            <section>
              <h4 class="text-md font-bold text-gray-800 mb-4 pb-2 border-b">Payment Details</h4>
              <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4">
                <div>
                  <label class="block text-sm font-semibold text-gray-700 mb-1">Total Agreed Price (RWF) *</label>
                  <input v-model.number="manualCheckinForm.agreedPrice" type="number" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-green-500 outline-none" placeholder="0">
                </div>
                <div>
                  <label class="block text-sm font-semibold text-gray-700 mb-1">Amount Paid (RWF)</label>
                  <input v-model.number="manualCheckinForm.amountPaid" type="number" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-green-500 outline-none" placeholder="0">
                </div>
                <div>
                  <label class="block text-sm font-semibold text-gray-700 mb-1">Payment Status</label>
                  <select v-model="manualCheckinForm.paymentStatus" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-green-500 outline-none">
                    <option value="full">Full Payment</option>
                    <option value="half">Half Payment</option>
                    <option value="deposit">Deposit Payment</option>
                    <option value="unpaid">Unpaid / Pay Later</option>
                  </select>
                </div>
                <div>
                  <label class="block text-sm font-semibold text-gray-700 mb-1">Payment Method</label>
                  <select v-model="manualCheckinForm.paymentMethod" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-green-500 outline-none">
                    <option value="Cash">Cash</option>
                    <option value="Momo">MoMo</option>
                    <option value="Card">Card</option>
                    <option value="Transfer">Bank Transfer</option>
                  </select>
                </div>
                <div class="sm:col-span-2 md:col-span-1 flex items-end pb-2">
                  <div class="text-sm font-bold text-gray-600">
                    Balance: <span class="text-red-600">{{ (manualCheckinForm.agreedPrice || 0) - (manualCheckinForm.amountPaid || 0) }} RWF</span>
                  </div>
                </div>
              </div>
            </section>
          </div>
          
          <div class="p-4 sm:p-6 border-t flex flex-col sm:flex-row gap-3 bg-gray-50">
            <button @click="showManualCheckinModal = false" class="flex-1 bg-white border border-gray-300 hover:bg-gray-100 text-gray-800 font-bold py-2 rounded-lg transition">Cancel</button>
            <button @click="createManualCheckin" :disabled="manualCheckinLoading" class="flex-1 bg-green-600 hover:bg-green-700 text-white font-bold py-2 rounded-lg transition disabled:opacity-50">
              {{ manualCheckinLoading ? 'Processing...' : 'Complete Check-In' }}
            </button>
          </div>
        </div>
      </div>

      <!-- Change Room Modal -->
      <div v-if="showChangeRoomModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-2 sm:p-4 z-50">
        <div class="bg-white rounded-xl shadow-2xl max-w-2xl w-full max-h-[95vh] overflow-hidden flex flex-col">
          <div class="p-4 sm:p-6 border-b flex justify-between items-center bg-orange-50">
            <h3 class="text-lg sm:text-xl font-bold text-orange-900">Change Guest Room</h3>
            <button @click="showChangeRoomModal = false" class="text-gray-500 hover:text-gray-700">
              <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
          </div>
          
          <div class="flex-1 overflow-y-auto p-4 sm:p-6 space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-sm font-semibold text-gray-700 mb-1">Guest Name</label>
                <input :value="changeRoomForm.guestObj.guestName" type="text" class="w-full border rounded-lg px-3 py-2 bg-gray-100/50 outline-none text-gray-500" disabled>
              </div>
              <div>
                <label class="block text-sm font-semibold text-gray-700 mb-1">Current Room</label>
                <input :value="changeRoomForm.oldRoomName" type="text" class="w-full border rounded-lg px-3 py-2 bg-gray-100/50 outline-none text-gray-500" disabled>
              </div>
              <div class="sm:col-span-2">
                <label class="block text-sm font-semibold text-gray-700 mb-1">Select New Room *</label>
                <select v-model="changeRoomForm.newRoomId" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-orange-500 outline-none font-medium">
                  <option value="" disabled>Select an available room</option>
                  <option v-for="room in rooms.filter(r => r.status === 'available' && r.isActive !== false)" :key="room.id" :value="room.id">
                    {{ room.name }} ({{ room.type }})
                  </option>
                </select>
              </div>
              <div>
                <label class="block text-sm font-semibold text-gray-700 mb-1">Price Difference (RWF)</label>
                <input v-model.number="changeRoomForm.priceDifference" type="number" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-orange-500 outline-none" placeholder="e.g. 5000 for upgrade, -2000 for downgrade">
                <p class="text-[10px] text-gray-500 mt-1">This amount will be added to the total stay price.</p>
              </div>
              <div>
                <label class="block text-sm font-semibold text-gray-700 mb-1">New Payment Received (RWF)</label>
                <input v-model.number="changeRoomForm.paymentAmount" type="number" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-orange-500 outline-none" placeholder="0">
              </div>
              <div v-if="changeRoomForm.paymentAmount > 0">
                <label class="block text-sm font-semibold text-gray-700 mb-1">Payment Method</label>
                <select v-model="changeRoomForm.paymentMethod" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-orange-500 outline-none">
                  <option value="Cash">Cash</option>
                  <option value="Momo">MoMo</option>
                  <option value="Card">Card</option>
                  <option value="Transfer">Bank Transfer</option>
                </select>
              </div>
              <div class="sm:col-span-2">
                <label class="block text-sm font-semibold text-gray-700 mb-1">Reason for Move (Optional)</label>
                <input v-model="changeRoomForm.reason" type="text" class="w-full border rounded-lg px-3 py-2 focus:ring-2 focus:ring-orange-500 outline-none" placeholder="e.g. Upgraded by request, Maintenance issue...">
              </div>
            </div>
          </div>
          
          <div class="p-4 sm:p-6 border-t flex flex-col sm:flex-row gap-3">
            <button @click="showChangeRoomModal = false" class="flex-1 bg-gray-100 hover:bg-gray-200 text-gray-800 font-bold py-2 rounded-lg transition">Cancel</button>
            <button @click="processRoomChange" :disabled="changeRoomLoading" class="flex-1 bg-orange-600 hover:bg-orange-700 text-white font-bold py-2 rounded-lg transition disabled:opacity-50">
              {{ changeRoomLoading ? 'Moving Guest...' : 'Confirm Room Change' }}
            </button>
          </div>
        </div>
      </div>

      <!-- QR Code Modal -->
      <div v-if="activeQRCode" class="fixed inset-0 bg-black bg-opacity-75 flex items-center justify-center p-4 z-[60]">
        <div class="bg-white rounded-2xl p-6 sm:p-8 max-w-sm w-full text-center">
          <h3 class="text-xl font-bold mb-4">Visitor Access QR Code</h3>
          <div class="bg-white p-4 inline-block rounded-xl shadow-sm mb-4 border">
            <qrcode-vue :value="activeQRCode.id" :size="200" level="H" />
          </div>
          <div class="text-left space-y-2 mb-6 bg-gray-50 p-4 rounded-lg text-sm">
            <p><strong>Visitor:</strong> {{ activeQRCode.fullName }}</p>
            <p><strong>Visiting:</strong> {{ activeQRCode.visitingPerson }} ({{ activeQRCode.apartmentRoom }})</p>
            <p><strong>Expiry:</strong> {{ formatDateReception(activeQRCode.expiryDateTime) }} {{ formatTime(activeQRCode.expiryDateTime) }}</p>
          </div>
          <button @click="activeQRCode = null" class="w-full bg-blue-600 text-white py-3 rounded-xl font-bold shadow-lg hover:bg-blue-700 transition">Close</button>
        </div>
      </div>

      <!-- Document Viewer Modal -->
      <div v-if="activeDocument.url" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-2 sm:p-4 z-50">
        <div class="bg-white rounded-lg shadow-xl max-w-4xl w-full max-h-[90vh] flex flex-col">
          <div class="p-3 sm:p-4 border-b flex justify-between items-center">
            <h3 class="text-base sm:text-lg font-medium truncate mr-2">{{ activeDocument.title }}</h3>
            <button 
              @click="activeDocument.url = null" 
              class="text-gray-500 hover:text-gray-700 p-1 rounded-full hover:bg-gray-100 flex-shrink-0"
            >
              <svg class="h-5 w-5 sm:h-6 sm:w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
              </svg>
            </button>
          </div>
          
          <div class="flex-1 overflow-auto p-2 sm:p-4">
            <img 
              v-if="activeDocument.fileType === 'image'" 
              :src="activeDocument.url" 
              :alt="activeDocument.title"
              class="max-w-full max-h-full object-contain mx-auto"
            />
            <iframe 
              v-else-if="activeDocument.fileType === 'pdf'"
              :src="`https://docs.google.com/gview?url=${encodeURIComponent(activeDocument.url)}&embedded=true`" 
              class="w-full h-full min-h-[50vh] sm:min-h-[70vh] border-0"
              frameborder="0"
            ></iframe>
            <div v-else class="flex items-center justify-center h-full">
              <div class="text-center">
                <svg class="mx-auto h-12 w-12 sm:h-16 sm:w-16 text-gray-400 mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/>
                </svg>
                <p class="text-gray-500 mb-4 text-sm sm:text-base">Cannot preview this file type in browser</p>
                <button 
                  @click="downloadDocument"
                  class="bg-blue-600 hover:bg-blue-700 text-white px-3 sm:px-4 py-2 rounded inline-flex items-center text-sm sm:text-base"
                >
                  Download Document
                </button>
              </div>
            </div>
          </div>
          
          <div class="p-3 sm:p-4 border-t flex flex-col sm:flex-row justify-between items-start sm:items-center gap-3 sm:gap-0">
            <div class="text-xs sm:text-sm text-gray-500">
              Document Type: {{ activeDocument.type === 'passport' ? 'Passport/ID' : 'Reservation' }}
            </div>
            <div class="flex space-x-2 sm:space-x-3 w-full sm:w-auto">
              <button 
                @click="openInNewTab"
                class="bg-gray-200 hover:bg-gray-300 text-gray-700 px-3 sm:px-4 py-2 rounded text-sm flex-1 sm:flex-initial"
              >
                <span class="hidden sm:inline">Open in New Tab</span>
                <span class="sm:hidden">Open</span>
              </button>
              <button 
                @click="downloadDocument"
                class="bg-blue-600 hover:bg-blue-700 text-white px-3 sm:px-4 py-2 rounded text-sm flex-1 sm:flex-initial"
              >
                Download
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Extend Stay Modal -->
    <div v-if="showExtendModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50">
      <div class="bg-white rounded-xl shadow-2xl max-w-md w-full overflow-hidden">
        <div class="p-4 border-b bg-blue-50 flex justify-between items-center">
          <h3 class="font-bold text-blue-900">Extend Stay - {{ selectedRoomToExtend?.name }}</h3>
          <button @click="showExtendModal = false" class="text-gray-500 hover:text-gray-700 text-xl">&times;</button>
        </div>
        <div class="p-6 space-y-4">
          <div>
            <label class="block text-sm font-semibold text-gray-700 mb-1">New Check-out Date/Time</label>
            <input v-model="extensionForm.newCheckOut" type="datetime-local" class="w-full border rounded-lg px-3 py-2">
          </div>
          <div>
            <label class="block text-sm font-semibold text-gray-700 mb-1">Additional Amount ({{ currentHotelCurrency }})</label>
            <input v-model.number="extensionForm.extraAmount" type="number" class="w-full border rounded-lg px-3 py-2">
          </div>
        </div>
        <div class="p-4 border-t flex gap-3 bg-gray-50">
          <button @click="showExtendModal = false" class="flex-1 py-2 border rounded-lg font-bold text-gray-600">Cancel</button>
          <button @click="confirmExtension" :disabled="extending" class="flex-1 py-2 bg-blue-600 text-white rounded-lg font-bold disabled:opacity-50">
            {{ extending ? 'Updating...' : 'Confirm Extension' }}
          </button>
        </div>
      </div>
    </div>

    <!-- Receipt / Slip Modal -->
    <div v-if="showReceiptModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50">
      <div class="bg-white rounded-xl shadow-2xl max-w-2xl w-full max-h-[90vh] flex flex-col">
        <div class="p-4 border-b flex justify-between items-center">
          <h3 class="font-bold">Booking Receipt / Slip</h3>
          <button @click="showReceiptModal = false" class="text-gray-500">&times;</button>
        </div>
        <div id="receipt-content" class="flex-1 overflow-y-auto p-8">
          <div class="text-center mb-8">
            <h1 class="text-3xl font-black text-blue-900 uppercase tracking-tighter">{{ assignedHotels.find(h => h.id === currentHotelId)?.name }}</h1>
            <p class="text-gray-500 text-xs font-bold uppercase tracking-widest mt-1">Official Stay Receipt</p>
          </div>
          
          <div class="grid grid-cols-2 gap-8 mb-8 pb-8 border-b border-gray-100">
            <div>
              <p class="text-[10px] text-gray-400 font-bold uppercase mb-2">Guest Details</p>
              <h2 class="text-xl font-bold text-gray-900">{{ currentCheckin?.guestName }}</h2>
              <p class="text-sm text-gray-600">{{ currentCheckin?.email }}</p>
              <p class="text-sm text-gray-600">{{ currentCheckin?.phone }}</p>
            </div>
            <div class="text-right">
              <p class="text-[10px] text-gray-400 font-bold uppercase mb-2">Room Info</p>
              <h2 class="text-xl font-bold text-blue-800">{{ selectedRoomToExtend?.name }}</h2>
              <p class="text-sm text-gray-600 uppercase">{{ selectedRoomToExtend?.type }}</p>
            </div>
          </div>

          <div class="space-y-4 mb-8">
            <div class="flex justify-between items-center py-2 border-b border-gray-50">
              <span class="text-xs font-bold text-gray-400 uppercase">Check-in</span>
              <span class="font-semibold text-gray-800">{{ formatDateReception(currentCheckin?.checkInDate) }} {{ formatTime(currentCheckin?.checkInDate) }}</span>
            </div>
            <div class="flex justify-between items-center py-2 border-b border-gray-50">
              <span class="text-xs font-bold text-gray-400 uppercase">Check-out</span>
              <span class="font-semibold text-gray-800">{{ formatDateReception(currentCheckin?.checkOutDate) }} {{ formatTime(currentCheckin?.checkOutDate) }}</span>
            </div>
            <div class="flex justify-between items-center py-2 border-b border-gray-50">
              <span class="text-xs font-bold text-gray-400 uppercase">Stay Source</span>
              <span class="font-semibold text-gray-800">{{ currentCheckin?.source || 'Walk-in' }}</span>
            </div>
          </div>

          <div class="bg-gray-50 rounded-xl p-6">
            <div class="grid grid-cols-2 gap-4 text-left">
              <div>
                <p class="text-[10px] text-gray-400 font-bold uppercase mb-1">Total Room Price</p>
                <p class="text-xl font-bold text-gray-900">{{ currentCheckin?.agreedPrice || currentCheckin?.amount || 0 }} {{ currentCheckin?.currency || 'RWF' }}</p>
              </div>
              <div>
                <p class="text-[10px] text-gray-400 font-bold uppercase mb-1">Amount Paid</p>
                <p class="text-xl font-bold text-green-600">{{ currentCheckin?.amount || 0 }} {{ currentCheckin?.currency || 'RWF' }}</p>
              </div>
              <div>
                <p class="text-[10px] text-gray-400 font-bold uppercase mb-1">Balance Remaining</p>
                <p class="text-xl font-bold text-red-600">{{ (currentCheckin?.agreedPrice || currentCheckin?.amount || 0) - (currentCheckin?.amount || 0) }} {{ currentCheckin?.currency || 'RWF' }}</p>
              </div>
              <div>
                <p class="text-[10px] text-gray-400 font-bold uppercase mb-1">Payment Status</p>
                <p class="text-sm font-bold uppercase text-blue-600">{{ currentCheckin?.paymentStatus || 'Paid' }}</p>
              </div>
              <div>
                <p class="text-[10px] text-gray-400 font-bold uppercase mb-1">Payment Method</p>
                <p class="text-sm font-bold text-gray-700">{{ currentCheckin?.paymentMethod || 'N/A' }}</p>
              </div>
              <div>
                <p class="text-[10px] text-gray-400 font-bold uppercase mb-1">Date & Time</p>
                <p class="text-[10px] font-bold text-gray-700">{{ currentCheckin?.checkedInAt ? (formatDateReception(currentCheckin.checkedInAt) + ' ' + formatTime(currentCheckin.checkedInAt)) : 'N/A' }}</p>
              </div>
            </div>
          </div>

          <div class="mt-12 text-center text-[10px] text-gray-400 font-medium leading-relaxed uppercase">
            <p>Thank you for staying at {{ assignedHotels.find(h => h.id === currentHotelId)?.name }}</p>
            <p class="mt-1">Powered by Bookello Property Management System</p>
          </div>
        </div>
        <div class="p-4 border-t flex gap-3 bg-gray-50">
          <button @click="printReceipt" class="flex-1 py-3 bg-blue-600 text-white rounded-lg font-bold shadow-lg shadow-blue-200 hover:bg-blue-700 transition-colors flex items-center justify-center">
            <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z"/>
            </svg>
            Print Receipt / Slip
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import { 
  collection, getDocs, getDoc, doc, updateDoc, 
  query, where, deleteDoc, addDoc, Timestamp
} from 'firebase/firestore'
import { getAuth, signOut } from 'firebase/auth'
import { db, auth } from '@/firebase'
import { useRouter } from 'vue-router'
import QrcodeVue from 'qrcode.vue'

// State
const mobileSidebarOpen = ref(false)
const loading = ref(true)
const guests = ref([])
const assignedHotels = ref([])
const currentHotelId = ref('')
const statusFilter = ref('all')
const searchQuery = ref('')
const activeDocument = ref({
  type: null,
  url: null,
  title: '',
  fileType: null
})
const currentUser = ref(null)

// Pagination
const currentPage = ref(1)
const pageSize = ref(10)

const activeTab = ref('monitoring') // 'monitoring', 'checkins' or 'visitors'
const visitors = ref([])
const showVisitorModal = ref(false)
const visitorSearchQuery = ref('')
const visitorStatusFilter = ref('all')
const visitorLoading = ref(false)
const activeQRCode = ref(null)

// Property Status
const rooms = ref([])
const roomLoading = ref(false)
const roomCounts = computed(() => {
  return {
    available: rooms.value.filter(r => r.status === 'available').length,
    occupied: rooms.value.filter(r => r.status === 'occupied').length,
    cleaning: rooms.value.filter(r => r.status === 'cleaning').length
  }
})

// Extend Stay & Receipt State
const showExtendModal = ref(false)
const showReceiptModal = ref(false)
const selectedRoomToExtend = ref(null)
const extending = ref(false)
const currentCheckin = ref(null)
const extensionForm = ref({
  newCheckOut: '',
  extraAmount: 0
})

const showManualCheckinModal = ref(false)
const manualCheckinLoading = ref(false)
const manualCheckinForm = ref({
  guestName: '',
  phone: '',
  email: '',
  idNumber: '',
  nationality: '',
  checkInDate: '',
  checkOutDate: '',
  roomId: '',
  agreedPrice: 0,
  amountPaid: 0,
  paymentStatus: 'unpaid', // 'full', 'half', 'deposit', 'unpaid'
  paymentMethod: 'Cash',
  stayType: 'daily' // 'daily', 'hourly'
})

const showChangeRoomModal = ref(false)
const changeRoomLoading = ref(false)
const changeRoomForm = ref({
  guestId: '',
  oldRoomId: '',
  oldRoomName: '',
  newRoomId: '',
  priceDifference: 0,
  paymentAmount: 0,
  paymentMethod: 'Cash',
  reason: '',
  guestObj: {}
})

const currentHotelCurrency = computed(() => {
  const hotel = assignedHotels.value.find(h => h.id === currentHotelId.value)
  return hotel?.currency || 'RWF'
})

const openExtendModal = async (room) => {
  selectedRoomToExtend.value = room
  extending.value = true
  try {
    const docSnap = await getDoc(doc(db, 'Checkins', room.currentGuestId))
    if (docSnap.exists()) {
      currentCheckin.value = { id: docSnap.id, ...docSnap.data() }
      // Set default new checkout to 24h later
      const checkOutVal = currentCheckin.value.checkOutDate
      const currentEnd = new Date(checkOutVal?.toDate?.() || checkOutVal)
      currentEnd.setDate(currentEnd.getDate() + 1)
      extensionForm.value.newCheckOut = currentEnd.toISOString().slice(0, 16)
      extensionForm.value.extraAmount = room.dailyPrice || 0
      showExtendModal.value = true
    } else {
      alert("Could not find active stay record for this room.")
    }
  } catch (error) {
    console.error("Error opening extension modal:", error)
  } finally {
    extending.value = false
  }
}

const confirmExtension = async () => {
  if (!selectedRoomToExtend.value || !currentCheckin.value) return

  // Date validation: Ensure new check-out is after check-in
  const checkInDate = new Date(currentCheckin.value.checkInDate)
  const newCheckOutDate = new Date(extensionForm.value.newCheckOut)
  
  if (newCheckOutDate <= checkInDate) {
    alert('New check-out date must be after check-in date')
    return
  }

  extending.value = true
  try {
    // Update Checkin document
    const currentAmount = Number(currentCheckin.value.amount || 0)
    const extraAmount = Number(extensionForm.value.extraAmount || 0)
    const newTotalAmount = currentAmount + extraAmount
    
    await updateDoc(doc(db, 'Checkins', currentCheckin.value.id), {
      checkOutDate: extensionForm.value.newCheckOut,
      amount: newTotalAmount,
      isExtended: true,
      lastExtendedAt: Timestamp.now()
    })
    
    alert("Stay extended successfully!")
    showExtendModal.value = false
    await fetchCheckins() // Refresh data
  } catch (error) {
    console.error("Error extending stay:", error)
    alert("Failed to extend stay.")
  } finally {
    extending.value = false
  }
}

const openReceiptModal = async (room) => {
  selectedRoomToExtend.value = room
  try {
    const docSnap = await getDoc(doc(db, 'Checkins', room.currentGuestId))
    if (docSnap.exists()) {
      currentCheckin.value = { id: docSnap.id, ...docSnap.data() }
      showReceiptModal.value = true
    } else {
      alert("Stay record not found.")
    }
  } catch (error) {
    console.error("Error fetching receipt:", error)
  }
}

const printReceipt = () => {
  const content = document.getElementById('receipt-content').innerHTML
  const printWindow = window.open('', '', 'height=600,width=800')
  printWindow.document.write('<html><head><title>Receipt</title>')
  printWindow.document.write('<link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">')
  printWindow.document.write('</head><body>')
  printWindow.document.write('<div class="p-8">')
  printWindow.document.write(content)
  printWindow.document.write('</div>')
  printWindow.document.write('</body></html>')
  printWindow.document.close()
  setTimeout(() => {
    printWindow.print()
  }, 500)
}

const arrivalsTodayCount = computed(() => {
  const todayStr = new Date().toISOString().split('T')[0]
  return guests.value.filter(g => g.checkInDate === todayStr).length
})

const newVisitor = ref({
  fullName: '',
  phone: '',
  email: '',
  idNumber: '',
  apartmentRoom: '',
  visitingPerson: '',
  visitDateTime: '',
  expiryDateTime: '',
  notes: '',
  visitorType: 'guest'
})

const router = useRouter()

const filteredAndSortedGuests = computed(() => {
  const filtered = guests.value.filter(guest => {
    // Filter by status
    const statusMatch = statusFilter.value === 'all' || guest.status === statusFilter.value
    
    // Filter by search query
    let searchMatch = true
    if (searchQuery.value) {
      searchMatch = guest.guestName.toLowerCase().includes(searchQuery.value.toLowerCase())
    }
    
    return statusMatch && searchMatch
  })
  
  // Sort by check-in date (newest first)
  return filtered.sort((a, b) => {
    const dateA = getDateForSorting(a.checkInDate)
    const dateB = getDateForSorting(b.checkInDate)
    return dateB - dateA // Descending order (newest first)
  })
})

// Total pages
const totalPages = computed(() => {
  const currentItems = activeTab.value === 'checkins' ? filteredAndSortedGuests.value : filteredAndSortedVisitors.value
  return Math.ceil(currentItems.length / pageSize.value)
})

const filteredAndSortedVisitors = computed(() => {
  const filtered = visitors.value.filter(visitor => {
    // Filter by status
    const statusMatch = visitorStatusFilter.value === 'all' || visitor.status === visitorStatusFilter.value
    
    // Filter by search query
    let searchMatch = true
    if (visitorSearchQuery.value) {
      searchMatch = visitor.fullName.toLowerCase().includes(visitorSearchQuery.value.toLowerCase()) || 
                    visitor.email.toLowerCase().includes(visitorSearchQuery.value.toLowerCase())
    }
    
    return statusMatch && searchMatch
  })
  
  // Sort by visit date (newest first)
  return filtered.sort((a, b) => {
    const dateA = getDateForSorting(a.visitDateTime)
    const dateB = getDateForSorting(b.visitDateTime)
    return dateB - dateA
  })
})

// Paginated data
const paginatedItems = computed(() => {
  const startIndex = (currentPage.value - 1) * pageSize.value
  const items = activeTab.value === 'checkins' ? filteredAndSortedGuests.value : filteredAndSortedVisitors.value
  return items.slice(startIndex, startIndex + pageSize.value)
})

// Visible pages for pagination
const visiblePages = computed(() => {
  const pages = []
  const maxVisiblePages = 5
  let startPage = Math.max(1, currentPage.value - Math.floor(maxVisiblePages / 2))
  let endPage = Math.min(totalPages.value, startPage + maxVisiblePages - 1)
  
  // Adjust if we're near the beginning
  if (endPage - startPage + 1 < maxVisiblePages) {
    startPage = Math.max(1, endPage - maxVisiblePages + 1)
  }
  
  for (let i = startPage; i <= endPage; i++) {
    pages.push(i)
  }
  
  return pages
})

// Watch for filter changes and reset to first page
watch([statusFilter, searchQuery], () => {
  currentPage.value = 1
})

// Helper function to normalize dates for sorting
const getDateForSorting = (date) => {
  if (!date) return new Date(0) // If no date, put at the end
  
  // Handle Firestore Timestamp objects
  if (date && typeof date.toDate === 'function') {
    return date.toDate()
  }
  
  // Handle Date objects
  if (date instanceof Date) {
    return date
  }
  
  // Handle string dates
  if (typeof date === 'string') {
    return new Date(date)
  }
  
  // Fallback
  return new Date(date || 0)
}

// Methods
const fetchUserData = async () => {
  try {
    const auth = getAuth()
    currentUser.value = auth.currentUser
    if (!currentUser.value) return

    // 1. Try fetching from 'staffs'
    let userDoc = await getDoc(doc(db, 'staffs', currentUser.value.uid))
    let userData = null
    
    if (userDoc.exists()) {
      userData = userDoc.data()
    } else {
      // 2. Try fetching from 'users' (Super Admin)
      userDoc = await getDoc(doc(db, 'users', currentUser.value.uid))
      if (userDoc.exists()) {
        userData = userDoc.data()
      }
    }

    if (!userData) {
      console.error("User not found in 'staffs' or 'users' collections")
      return
    }

    // Get hotel IDs
    const hotelIds = Array.isArray(userData.hotelIds) 
      ? userData.hotelIds 
      : userData.hotelId ? [userData.hotelId] : []

    // If no assigned hotels and it's a superadmin, check URL params
    const urlParams = new URLSearchParams(window.location.search)
    const urlHotelId = urlParams.get('hotelId')
    if (hotelIds.length === 0 && urlHotelId) {
      hotelIds.push(urlHotelId)
    }

    // Fetch hotel details
    const hotelPromises = hotelIds.map(id => getDoc(doc(db, 'Hotels', id)))
    const hotelSnapshots = await Promise.all(hotelPromises)
    
    assignedHotels.value = hotelSnapshots
      .filter(snap => snap.exists())
      .map(snap => ({ id: snap.id, ...snap.data() }))
    
    // Set current hotel (prioritize URL param if present and allowed)
    if (urlHotelId && assignedHotels.value.some(h => h.id === urlHotelId)) {
      currentHotelId.value = urlHotelId
    } else {
      currentHotelId.value = assignedHotels.value[0]?.id || ''
    }
    
    console.log("Logged in as:", userData.role, "| Assigned hotels:", assignedHotels.value.length, "| Current hotel:", currentHotelId.value)
  } catch (error) {
    console.error("Error fetching user data:", error)
  }
}



const fetchCheckins = async () => {
  if (!currentHotelId.value) {
    guests.value = []
    loading.value = false
    return
  }

  loading.value = true
  try {
    const checkinsQuery = query(
      collection(db, 'Checkins'),
      where('hotelId', '==', currentHotelId.value)
    )
    
    const checkinsSnapshot = await getDocs(checkinsQuery)
    console.log(`Fetched ${checkinsSnapshot.docs.length} checkins for hotel ${currentHotelId.value}`)
    
    guests.value = checkinsSnapshot.docs.map(doc => {
      const data = doc.data()
      return { 
        id: doc.id, 
        ...data,
        status: data.status === 'checked-in' ? 'checked-in' : 'pending',
        checkInDate: data.checkInDate?.toDate?.() || data.checkInDate,
        checkOutDate: data.checkOutDate?.toDate?.() || data.checkOutDate,
        checkedInAt: data.checkedInAt?.toDate?.() || data.checkedInAt
      }
    })
  } catch (error) {
    console.error("Error fetching check-ins:", error)
  } finally {
    loading.value = false
  }
}

const fetchVisitors = async () => {
  if (!currentHotelId.value) {
    visitors.value = []
    visitorLoading.value = false
    return
  }

  visitorLoading.value = true
  try {
    const visitorsQuery = query(
      collection(db, 'Visitors'),
      where('hotelId', '==', currentHotelId.value)
    )
    
    const visitorsSnapshot = await getDocs(visitorsQuery)
    visitors.value = visitorsSnapshot.docs.map(doc => {
      const data = doc.data()
      return { 
        id: doc.id, 
        ...data,
        visitDateTime: data.visitDateTime?.toDate?.() || data.visitDateTime,
        expiryDateTime: data.expiryDateTime?.toDate?.() || data.expiryDateTime,
        arrivedAt: data.arrivedAt?.toDate?.() || data.arrivedAt,
        leftAt: data.leftAt?.toDate?.() || data.leftAt
      }
    })
  } catch (error) {
    console.error("Error fetching visitors:", error)
  } finally {
    visitorLoading.value = false
  }
}

const createVisitorAccess = async () => {
  if (!newVisitor.value.fullName || !newVisitor.value.email || !newVisitor.value.visitDateTime || !newVisitor.value.expiryDateTime) {
    alert('Please fill in all required fields')
    return
  }

  // Date validation: Ensure expiry is after visit date
  const visitDate = new Date(newVisitor.value.visitDateTime)
  const expiryDate = new Date(newVisitor.value.expiryDateTime)
  
  if (expiryDate <= visitDate) {
    alert('Expiry date must be after visit date')
    return
  }

  try {
    visitorLoading.value = true
    const visitorData = {
      ...newVisitor.value,
      hotelId: currentHotelId.value,
      status: 'pending',
      createdAt: new Date(),
      createdBy: currentUser.value.uid
    }

    const docRef = await addDoc(collection(db, 'Visitors'), visitorData)
    
    // Add to local state
    visitors.value.unshift({ id: docRef.id, ...visitorData })
    
    showVisitorModal.value = false
    // Reset form
    newVisitor.value = {
      fullName: '',
      phone: '',
      email: '',
      idNumber: '',
      apartmentRoom: '',
      visitingPerson: '',
      visitDateTime: '',
      expiryDateTime: '',
      notes: '',
      visitorType: 'guest'
    }
    
    alert('Visitor access created and email will be sent shortly')
  } catch (error) {
    console.error('Error creating visitor access:', error)
    alert('Failed to create visitor access: ' + error.message)
  } finally {
    visitorLoading.value = false
  }
}

const createManualCheckin = async () => {
  if (!manualCheckinForm.value.guestName || !manualCheckinForm.value.phone || !manualCheckinForm.value.roomId || !manualCheckinForm.value.checkInDate || !manualCheckinForm.value.checkOutDate) {
    alert('Please fill in all required fields')
    return
  }

  // Date validation: Ensure check-out is after check-in
  const checkInDate = new Date(manualCheckinForm.value.checkInDate)
  const checkOutDate = new Date(manualCheckinForm.value.checkOutDate)
  
  if (checkOutDate <= checkInDate) {
    alert('Check-out date must be after check-in date')
    return
  }

  try {
    manualCheckinLoading.value = true
    
    const selectedRoom = rooms.value.find(r => r.id === manualCheckinForm.value.roomId)
    
    const checkinData = {
      guestName: manualCheckinForm.value.guestName,
      phone: manualCheckinForm.value.phone,
      email: manualCheckinForm.value.email || '',
      idNumber: manualCheckinForm.value.idNumber,
      nationality: manualCheckinForm.value.nationality || '',
      checkInDate: manualCheckinForm.value.checkInDate,
      checkOutDate: manualCheckinForm.value.checkOutDate,
      roomId: manualCheckinForm.value.roomId,
      roomName: selectedRoom?.name || 'Unknown',
      stayType: manualCheckinForm.value.stayType,
      agreedPrice: manualCheckinForm.value.agreedPrice,
      amount: manualCheckinForm.value.amountPaid, // amount paid
      balance: manualCheckinForm.value.agreedPrice - manualCheckinForm.value.amountPaid,
      paymentStatus: manualCheckinForm.value.paymentStatus,
      paymentMethod: manualCheckinForm.value.paymentMethod,
      hotelId: currentHotelId.value,
      status: 'checked-in',
      source: 'Walk-in (Manual)',
      createdAt: Timestamp.now(),
      checkedInAt: Timestamp.now(),
      checkedInBy: currentUser.value.uid,
      currency: 'RWF'
    }

    const docRef = await addDoc(collection(db, 'Checkins'), checkinData)
    
    // Update main room status
    await updateDoc(doc(db, 'Rooms', manualCheckinForm.value.roomId), {
      status: 'occupied',
      currentGuestId: docRef.id,
      currentGuestName: manualCheckinForm.value.guestName
    })

    // HANDLE MULTI-UNIT LOGIC
    // Case 1: If we booked a Parent Unit, mark all its children as occupied
    const room = rooms.value.find(r => r.id === manualCheckinForm.value.roomId)
    if (room?.isParent) {
      const children = rooms.value.filter(r => r.parentId === room.id)
      for (const child of children) {
        await updateDoc(doc(db, 'Rooms', child.id), {
          status: 'occupied',
          currentGuestId: docRef.id, // Linked to same checkin
          currentGuestName: `Full Unit: ${manualCheckinForm.value.guestName}`
        })
      }
    }

    // Case 2: If we booked a Child Unit, mark the Parent as occupied
    if (room?.parentId) {
      await updateDoc(doc(db, 'Rooms', room.parentId), {
        status: 'occupied',
        currentGuestId: docRef.id,
        currentGuestName: `Sub-unit: ${manualCheckinForm.value.guestName}`
      })
    }
    
    // Add to local state
    guests.value.unshift({ id: docRef.id, ...checkinData })
    
    // Refresh rooms
    await fetchRooms()
    
    showManualCheckinModal.value = false
    // Reset form
    manualCheckinForm.value = {
      guestName: '',
      phone: '',
      email: '',
      idNumber: '',
      nationality: '',
      checkInDate: '',
      checkOutDate: '',
      roomId: '',
      agreedPrice: 0,
      amountPaid: 0,
      paymentStatus: 'unpaid',
      paymentMethod: 'Cash',
      stayType: 'daily'
    }
    
    alert('Manual check-in completed successfully')
  } catch (error) {
    console.error('Error creating manual check-in:', error)
    alert('Failed to complete check-in: ' + error.message)
  } finally {
    manualCheckinLoading.value = false
  }
}

const markVisitorStatus = async (visitorId, status) => {
  const statusLabels = { 'arrived': 'Arrived', 'left': 'Left' }
  if (!confirm(`Mark this visitor as ${statusLabels[status]}?`)) return
  
  try {
    const now = new Date()
    const updateData = { status }
    if (status === 'arrived') updateData.arrivedAt = now
    if (status === 'left') updateData.leftAt = now

    await updateDoc(doc(db, 'Visitors', visitorId), updateData)

    // Update local state
    visitors.value = visitors.value.map(v => 
      v.id === visitorId 
        ? { ...v, ...updateData }
        : v
    )
  } catch (error) {
    console.error('Error updating visitor status:', error)
    alert('Failed to update visitor status: ' + error.message)
  }
}

const deleteVisitor = async (visitorId) => {
  if (!confirm('Are you sure you want to delete this visitor record?')) return;
  
  try {
    await deleteDoc(doc(db, 'Visitors', visitorId));
    visitors.value = visitors.value.filter(v => v.id !== visitorId);
    alert('Visitor record deleted');
  } catch (error) {
    console.error('Error deleting visitor:', error);
    alert('Failed to delete visitor: ' + error.message);
  }
}

const showQRCode = (visitor) => {
  activeQRCode.value = visitor
}

const deleteCheckin = async (checkinId) => {
  if (!confirm('Are you sure you want to delete this check-in?')) return;
  
  try {
    await deleteDoc(doc(db, 'Checkins', checkinId));
    
    // Remove from local state
    guests.value = guests.value.filter(guest => guest.id !== checkinId);
    
    alert('Check-in deleted successfully');
  } catch (error) {
    console.error('Error deleting check-in:', error);
    alert('Failed to delete check-in: ' + error.message);
  }
}

const updateRoomStatusLocal = async (roomId, status) => {
  try {
    await updateDoc(doc(db, 'Rooms', roomId), { status })
    rooms.value = rooms.value.map(r => r.id === roomId ? { ...r, status } : r)
  } catch (error) {
    console.error('Error updating status:', error)
    alert('Failed to update: ' + error.message)
  }
}

const quickCheckOut = async (room) => {
  if (!confirm(`Check out ${room.currentGuestName}?`)) return
  try {
    const guestId = room.currentGuestId
    if (guestId) {
      await updateDoc(doc(db, 'Checkins', guestId), {
        status: 'checked-out',
        checkedOutAt: new Date()
      })
    }
    
    await updateDoc(doc(db, 'Rooms', room.id), {
      status: 'cleaning',
      currentGuestId: null,
      currentGuestName: null
    })
    
    // Refresh
    await fetchRooms()
    await fetchCheckins()
    alert('Check-out completed!')
  } catch (error) {
    console.error('Check-out error:', error)
    alert('Error: ' + error.message)
  }
}

const markAsCheckedOut = async (guest) => {
  if (!confirm(`Mark ${guest.guestName} as checked-out? Room ${guest.roomName} will be set to cleaning.`)) return
  
  try {
    const now = new Date()
    // 1. Update Checkin status
    await updateDoc(doc(db, 'Checkins', guest.id), {
      status: 'checked-out',
      checkedOutAt: now
    })

    // 2. Update Room status to cleaning
    if (guest.roomId) {
      const room = rooms.value.find(r => r.id === guest.roomId)
      
      await updateDoc(doc(db, 'Rooms', guest.roomId), {
        status: 'cleaning',
        currentGuestId: null,
        currentGuestName: null
      })

      // MULTI-UNIT LOGIC
      // Case 1: If Parent was checked out, release all children linked to this guest
      if (room?.isParent) {
        const children = rooms.value.filter(r => r.parentId === room.id)
        for (const child of children) {
          if (child.currentGuestId === guest.id) {
            await updateDoc(doc(db, 'Rooms', child.id), {
              status: 'cleaning',
              currentGuestId: null,
              currentGuestName: null
            })
          }
        }
      }

      // Case 2: If Child was checked out, check if parent can be released
      if (room?.parentId) {
        // Find all other siblings
        const siblings = rooms.value.filter(r => r.parentId === room.parentId && r.id !== room.id)
        // Check if ANY sibling is still occupied
        const isAnySiblingActive = siblings.some(s => s.status === 'occupied')
        
        if (!isAnySiblingActive) {
          await updateDoc(doc(db, 'Rooms', room.parentId), {
            status: 'cleaning',
            currentGuestId: null,
            currentGuestName: null
          })
        }
      }
    }

    await fetchRooms() // Refresh room status
    await fetchCheckins()
    
    alert('Check-out completed. Room set to cleaning status.')
  } catch (error) {
    console.error('Error checking out guest:', error)
    alert('Failed to check out: ' + error.message)
  }
}

const openChangeRoomModal = (room) => {
  if (!room.currentGuestId) return
  const guest = guests.value.find(g => g.id === room.currentGuestId)
  if (!guest) return
  openChangeRoomModalFromGuest(guest)
}

const openChangeRoomModalFromGuest = (guest) => {
  changeRoomForm.value = {
    guestId: guest.id,
    oldRoomId: guest.roomId,
    oldRoomName: guest.roomName,
    newRoomId: '',
    priceDifference: 0,
    paymentAmount: 0,
    paymentMethod: 'Cash',
    reason: '',
    guestObj: guest
  }
  showChangeRoomModal.value = true
}

const processRoomChange = async () => {
  if (!changeRoomForm.value.newRoomId) {
    alert('Please select a new room')
    return
  }

  const { guestId, oldRoomId, oldRoomName, newRoomId, priceDifference, paymentAmount, paymentMethod, reason, guestObj } = changeRoomForm.value

  const newRoom = rooms.value.find(r => r.id === newRoomId)
  if (!newRoom) return

  changeRoomLoading.value = true
  try {
    const now = new Date()
    
    // Update Checkin document
    const newHistoryEntry = {
      oldRoomId,
      oldRoomName,
      newRoomId: newRoom.id,
      newRoomName: newRoom.name,
      date: now,
      staffId: currentUser.value.uid,
      priceDifference: priceDifference || 0,
      reason: reason || ''
    }

    const checkinRef = doc(db, 'Checkins', guestId)
    const newTotalPrice = (guestObj.agreedPrice || 0) + (priceDifference || 0)
    const newPaidAmount = (guestObj.amount || 0) + (paymentAmount || 0)
    const newBalance = newTotalPrice - newPaidAmount

    const newHistory = [...(guestObj.roomChangeHistory || []), newHistoryEntry]

    const updatePayload = {
      roomId: newRoom.id,
      roomName: newRoom.name,
      agreedPrice: newTotalPrice,
      amount: newPaidAmount,
      balance: newBalance,
      roomChangeHistory: newHistory,
      updatedAt: Timestamp.now()
    }
    if (paymentAmount > 0) {
      updatePayload.paymentMethod = paymentMethod
    }
    await updateDoc(checkinRef, updatePayload)

    // Update Old Room
    const oldRoom = rooms.value.find(r => r.id === oldRoomId)
    if (oldRoom) {
      await updateDoc(doc(db, 'Rooms', oldRoomId), {
        status: 'cleaning',
        currentGuestId: null,
        currentGuestName: null
      })

      // Multiunit logic (clean up parent/child if needed)
      if (oldRoom.isParent) {
        const children = rooms.value.filter(r => r.parentId === oldRoom.id)
        for (const child of children) {
          if (child.currentGuestId === guestId) {
            await updateDoc(doc(db, 'Rooms', child.id), {
              status: 'cleaning',
              currentGuestId: null,
              currentGuestName: null
            })
          }
        }
      }
      if (oldRoom.parentId) {
        const siblings = rooms.value.filter(r => r.parentId === oldRoom.parentId && r.id !== oldRoom.id)
        const isAnySiblingActive = siblings.some(s => s.status === 'occupied')
        if (!isAnySiblingActive) {
          await updateDoc(doc(db, 'Rooms', oldRoom.parentId), {
            status: 'cleaning',
            currentGuestId: null,
            currentGuestName: null
          })
        }
      }
    }

    // Update New Room
    await updateDoc(doc(db, 'Rooms', newRoom.id), {
      status: 'occupied',
      currentGuestId: guestId,
      currentGuestName: guestObj.guestName
    })

    // Sub-unit occupancy logic for the NEW room
    if (newRoom.isParent) {
      const children = rooms.value.filter(r => r.parentId === newRoom.id)
      for (const child of children) {
        await updateDoc(doc(db, 'Rooms', child.id), {
          status: 'occupied',
          currentGuestId: guestId,
          currentGuestName: `Full Unit: ${guestObj.guestName}`
        })
      }
    }
    if (newRoom.parentId) {
      await updateDoc(doc(db, 'Rooms', newRoom.parentId), {
        status: 'occupied',
        currentGuestId: guestId,
        currentGuestName: `Sub-unit: ${guestObj.guestName}`
      })
    }
    
    // Refresh entirely after batch complete
    await fetchRooms()
    await fetchCheckins()

    alert('Room changed successfully.')
    showChangeRoomModal.value = false
  } catch (error) {
    console.error('Error changing room:', error)
    alert('Failed to change room. ' + error.message)
  } finally {
    changeRoomLoading.value = false
  }
}


const markAsCheckedIn = async (guestId) => {
  if (!confirm('Mark this guest as checked-in?')) return
  
  try {
    const now = new Date() // Just use a regular JavaScript Date object
    await updateDoc(doc(db, 'Checkins', guestId), {
      status: 'checked-in',
      checkedInAt: now, // Firestore will automatically convert this to a Timestamp
      checkedInBy: currentUser.value.uid
    })

    // Update local state with the same Date object
    guests.value = guests.value.map(guest => 
      guest.id === guestId 
        ? { ...guest, status: 'checked-in', checkedInAt: now }
        : guest
    )
  } catch (error) {
    console.error('Error checking in guest:', error)
    alert('Failed to check in guest: ' + error.message)
  }
}

const viewDocument = (url, type) => {
  if (!url) {
    alert('Document not available')
    return
  }
  
  const fileType = url.toLowerCase().includes('.pdf') ? 'pdf' : 'image'
  
  activeDocument.value = {
    type,
    url,
    title: type === 'passport' ? 'Passport/ID Document' : 'Reservation Confirmation',
    fileType
  }
}

const openInNewTab = () => {
  window.open(activeDocument.value.url, '_blank')
}

const downloadDocument = () => {
  const link = document.createElement('a')
  link.href = activeDocument.value.url
  link.download = activeDocument.value.title.replace(/\s+/g, '_').toLowerCase()
  link.target = '_blank'
  document.body.appendChild(link)
  link.click()
  document.body.removeChild(link)
}

const downloadReport = () => {
  const csvContent = "data:text/csv;charset=utf-8," +
    "Guest Name,Check-In Date,Check-Out Date,Status,Checked-In At\n" +
    filteredAndSortedGuests.value.map(guest => 
      `"${guest.guestName}","${formatDateReception(guest.checkInDate)}","${formatDateReception(guest.checkOutDate)}","${guest.status}","${guest.checkedInAt ? formatTime(guest.checkedInAt) : 'N/A'}"`
    ).join("\n")
  
  const encodedUri = encodeURI(csvContent)
  const link = document.createElement("a")
  link.setAttribute("href", encodedUri)
  link.setAttribute("download", `guest_checkins_${currentHotelId.value}.csv`)
  document.body.appendChild(link)
  link.click()
  document.body.removeChild(link)
}

const clearFilters = () => {
  statusFilter.value = 'all'
  searchQuery.value = ''
  currentPage.value = 1
}

const logout = async () => {
  try {
    await signOut(auth)
    router.push('/')
  } catch (error) {
    console.error('Logout error:', error)
  }
}

// Helpers
const formatDateReception = (date) => {
  if (!date) return 'N/A'
  return new Date(date).toLocaleDateString('en-US', { 
    year: 'numeric', 
    month: 'short', 
    day: 'numeric' 
  })
}

const formatTime = (date) => {
  if (!date) return 'N/A'
  return new Date(date).toLocaleTimeString('en-US', { 
    hour: '2-digit', 
    minute: '2-digit' 
  })
}

const statusClass = (status) => {
  return {
    'pending': 'bg-yellow-100 text-yellow-800',
    'checked-in': 'bg-green-100 text-green-800'
  }[status] || 'bg-gray-100 text-gray-800'
}

// Lifecycle
const fetchRooms = async () => {
  if (!currentHotelId.value) {
    console.warn('fetchRooms skipped: currentHotelId is empty')
    rooms.value = []
    return
  }
  roomLoading.value = true
  try {
    console.log(`Fetching rooms for hotelId: "${currentHotelId.value}"`)
    const q = query(collection(db, 'Rooms'), where('hotelId', '==', currentHotelId.value))
    const snapshot = await getDocs(q)
    console.log(`Found ${snapshot.docs.length} rooms for hotel ${currentHotelId.value}`)
    
    rooms.value = snapshot.docs.map(doc => {
      const data = doc.data()
      if (data.hotelId !== currentHotelId.value) {
        console.warn(`Room ${doc.id} has mismatching hotelId: expected ${currentHotelId.value}, got ${data.hotelId}`)
      }
      return { id: doc.id, ...data }
    })
  } catch (error) {
    console.error('Error fetching rooms:', error)
  } finally {
    roomLoading.value = false
  }
}

onMounted(async () => {
  await fetchUserData()
  await fetchCheckins()
  await fetchVisitors()
  await fetchRooms()
})

watch(currentHotelId, async () => {
  await fetchCheckins()
  await fetchVisitors()
  await fetchRooms()
})

watch(activeTab, () => {
  currentPage.value = 1
})

// Manual Check-in Watchers
watch(() => manualCheckinForm.value.stayType, (newType) => {
  const now = new Date()
  if (newType === 'daily') {
    const tomorrow = new Date(now)
    tomorrow.setDate(tomorrow.getDate() + 1)
    manualCheckinForm.value.checkInDate = now.toISOString().slice(0, 16)
    manualCheckinForm.value.checkOutDate = tomorrow.toISOString().slice(0, 16)
  } else if (newType === 'monthly') {
    const nextMonth = new Date(now)
    nextMonth.setMonth(nextMonth.getMonth() + 1)
    manualCheckinForm.value.checkInDate = now.toISOString().slice(0, 16)
    manualCheckinForm.value.checkOutDate = nextMonth.toISOString().slice(0, 16)
  } else {
    // Hourly
    const hoursLater = new Date(now)
    hoursLater.setHours(hoursLater.getHours() + 3)
    manualCheckinForm.value.checkInDate = now.toISOString().slice(0, 16)
    manualCheckinForm.value.checkOutDate = hoursLater.toISOString().slice(0, 16)
  }
})

watch(() => manualCheckinForm.value.roomId, (newId) => {
  if (!newId) return
  const room = rooms.value.find(r => r.id === newId)
  if (room) {
    manualCheckinForm.value.agreedPrice = room.dailyPrice || 0
  }
})
</script>

<style scoped>
.router-link-active {
  @apply bg-blue-700;
}

/* Add custom breakpoint for extra small screens */
@media (min-width: 375px) {
  .xs\:flex-row {
    flex-direction: row;
  }
  
  .xs\:items-center {
    align-items: center;
  }
  
  .xs\:flex-initial {
    flex: initial;
  }
  
  .xs\:text-base {
    font-size: 1rem;
    line-height: 1.5rem;
  }
}
</style>